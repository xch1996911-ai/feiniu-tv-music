# 接手开发交接（Codex / 新同学）

> 读这一份就能开始干活。**先读 §0、§1，动手前读 §4「铁律」。**
> 需要知道「为什么代码写成这样」时：本仓库的类头注释就是设计决策记录，
> 改任何组件前先读它的 `///` 首段（尤其是「为什么」）。
>
> 机器环境/发版通道（本机没有 Flutter 时怎么跑质量门、怎么出 APK）不在仓库里，
> 单独一份 `本机环境与发版通道.md`，见到实物了就照它做。

---

## 0. 30 秒摘要

| 项 | 值 |
|---|---|
| 是什么 | 飞牛 fnOS「音乐」套件的 **Android TV 客厅播放器**（遥控器 D-pad 优先） |
| 包名 | `com.feiniu.tv.music`（**不许改**：一改就覆盖安装失败） |
| 当前版本 | `0.3.2+5`，通道 `UI2.0-DEV3` |
| 最近一次交付 | commit `301919f`（已推 `main`），CI 绿，`flutter analyze` 零 issue，`flutter test` **628 全绿** |
| 本轮最新改动 | **焦点层级 + Mini Player 交互**（DEV3，见 §3.3）—— 已过质量门，**尚未上真机** |
| 真机状态 | 海信 E7N Pro 85"（VIDDA）。2026-10-03 首次端到端跑通。**DEV1 / DEV2 / DEV3 三轮都未上真机**（该电视 ADB 5555 常关），待在 §7 的清单逐项回归 |
| 构建环境 | 交付机**没有 Flutter/JDK**；质量门靠 GitHub Actions（Flutter **固定 3.47.6**），APK 靠局域网 NAS 容器（见 `本机环境与发版通道.md`） |
| 仓库 | `github.com:xch1996911-ai/feiniu-tv-music`，分支 `main` |

**别信 README.md 的「当前阶段状态」**：它停在 2026-10 的 Phase 1（写的是「沙箱无 SDK / 验证 BLOCKED」），
早已不是事实。现状以本文件为准。

---

## 1. 产品边界（别做进去的东西）

**做**
- 单用户、局域网：电视 App ↔ 用户的飞牛 NAS（「fnOS 音乐」服务）。
- 遥控器优先：所有交互必须能只用 上/下/左/右/OK/BACK 完成；焦点永远可见。
- 内容：首页（Bento 四卡 + 最近播放）、音乐库、歌手/专辑/风格、收藏、最近、最近添加、搜索（汉字拼音模糊）、全屏播放页 + 歌词、播放队列、手机扫码遥控网页、诊断页。

**不做（明确拍板过的）**
- 不做多用户 / 账号体系；不做在线音乐流媒体平台对接（在线**歌词**除外）。
- 不做软件音量条（电视侧音量交给电视遥控）。
- 不做 4K 全尺寸实时高斯模糊（性能取舍：取 192px 副本模糊后拉伸 + `RepaintBoundary` 缓存）。
- 不做网页式炫技动效；视觉是低饱和冷色 + 细焦点环 + 轻浮起（`TvLift`）。
- 收藏**只存本机**：NAS 接口只有只读 `isFavorite`、**没有写接口**。

---

## 2. 代码地图（83 个 lib 文件，50 个测试文件）

```
lib/
  main.dart              入口。铁律：runApp 之前不许 await（黑屏事故的根因）
  boot/boot_screen.dart  引导页：三步初始化，每一步 try/catch + 超时 + 画在屏幕上
  app/app.dart           Provider 装配（PlaybackRepository 全局唯一实例）
  app/theme.dart         设计 token：配色/TvRadii/TvSpacing/TvMotion/TvLift/TvHalo

  core/                  branding(版本号) / build_identity(dart-define 五键) /
                         diagnostics(诊断页数据面：真机取证入口) / result / exceptions / log
  domain/                Track / Album / Artist / PagedResult / Lyric / Pinyin / 搜索索引 …
  repositories/          ★ 业务状态都在这：Playback(队列+模式+串行加载链) /
                         Library(分页+全库索引) / LocalLibrary(收藏·最近·最近添加·本机状态) /
                         Music(音源 URL+鉴权头) / Lyric(三段式) / Auth
  servers/               MusicServerProvider 抽象 + fnos/ 实现(client/endpoints/error_codes/auth)
  playback/              AudioHandler(just_audio+audio_service) / PlaybackLauncher /
                         MediaSession / 端口抽象
  services/              SecureStore(Keystore) / CatalogueStore / SearchIndexStore /
                         search_service / OnlineLyricSource / remote/(手机遥控 QR+HTTP)
  ui/
    shell/app_shell.dart ★ 全 App 唯一舞台：导航栏 + 舞台内容 + Mini Player +
                         PopScope 唯一注册点（BACK 由这里逐层裁决）
    shell/shell_stage.dart  舞台枚举
    focus/stage_focus.dart  ★ 三层焦点语义 + 焦点记忆 + 页面默认焦点（DEV3 新增，见 §3.3）
    pages/               home / track_list(最近添加·最近播放) / song_list(音乐库) /
                         favorites / overview(歌手·专辑·风格概览与详情) / search /
                         player_page / login_page / diagnostics / remote_control
    widgets/             track_row / mini_player / tv_focus / tv_glass / nav_rail /
                         queue_sheet / lyric_view / tv_keyboard / cover_image / empty_state …
    tv_display.dart      显示档位：compactTV / standardTV / large4KTV（按逻辑视口 + 物理尺寸判）
```

依赖方向：`ui → repositories → servers(fnos)`。**UI 不直接 import `servers/fnos/*`**。
要接新音乐服务：新增一个 `MusicServerProvider` 实现，不动接口。

**数据流一句话**：`TrackRow.onPressed → Shell 拿列表调 PlaybackRepository.playQueue(tracks, startIndex, source) → MusicRepository.buildStreamUrl → PlaybackEngine 加载/播放 → 同一份状态喂给 Mini Player / 播放页 / 歌词 / 队列面板`。
所有界面订阅的是**同一个** `PlaybackRepository`，没有第二份播放状态。

---

## 3. 三条主链路（要改就改在这几条线上）

### 3.1 启动与登录

- `main()` 同步 `runApp(BootApp())` → 引导页分步初始化（日志写进 `BootLog`，逐节点落盘）。
- 登录页（`login_page.dart`）有自己的焦点链与两种键盘路径：应用内遥控器键盘（`tv_keyboard.dart`，完全可控）/ 系统 IME（受 Android 限制，见 §6）。
- 凭据只进 `SecureStore`（Android Keystore）：token；密码**默认不存**，勾选「记住密码」才存 **sha256**。会话 host 与「上次成功地址」分两个 key（后者 `clearSession()` 不删）。

### 3.2 播放状态机（`lib/repositories/playback_repository.dart`）

- 唯一队列状态：`tracks / currentIndex / mode / source / 随机计划`。
- 加载是**串行 Future 链** `_loadChain` + **generation 令牌**；`PlaybackLauncher` 让 `play()` 立即返回（`await play()` 会挂到播完——那是「界面是 B、耳朵里是 A」的根因）。
- 四种模式：顺序 / 列表循环 / 单曲循环 / 随机。**随机以 `guid` 为身份**，手动下一首与播完自动接续走同一份计划；「上一首」回放 `_history`。
- `ProcessingState.completed` 判**边沿**；`notifyListeners` after dispose 会炸 → 用 `_safeNotify`。
- `PlaybackHandler` 必须显式实现 `skipToNext/Previous`；底层 `LoopMode` 恒 `off`。
- 任何异步都可能「不返回也不抛异常」→ 一律**硬超时**；错误用 `Result<T>` + `AppError`
  （`tokenExpired=99999` 可静默重登；`auth=120001` 必须重新登录）。

### 3.3 焦点系统（TV 端最重要、也最容易被改坏的部分）

导航键只有一条语义：**第一语义永远是「在可见层级间移动焦点」**。
「展开菜单 / 执行命令」只能是 OK / 长按，**绝不绑在方向键上**。

**三层语义**（`lib/ui/focus/stage_focus.dart`，判据是 `debugLabel` 前缀）：

| 层 | 前缀 | 说明 |
|---|---|---|
| A 内容层 | 其余全部 | 列表行、Bento 卡、最近播放格、页头按钮 |
| B Mini 主控层 | `mini.*` | 固定 **5** 项：封面 → 上一首 → 播放暂停 → 下一首 → 队列 |
| C 次级功能层 | `extra.*` | 收藏 / 播放模式（顺序·列表循环·单曲循环·随机）/ 播放队列。**只在展开时挂树**，未展开不参与遍历 |
| 另：`nav.*` / `shell.search` | 侧栏与搜索 | 不被当作内容记忆 |
| 另：`player.*` / `queue.*` | 覆盖层 | 全屏播放页 / 队列面板 |

规则：
- 进页面**默认焦点由页面自己登记**：`StageFocus.registerDefault(node)`。列表页 = **第一首歌的整行**；收藏页 = 「播放」主按钮。
- 切页/返回后的**标签级恢复**只对 `stage.register(node)` 过的节点有效（今天只有首页四张卡）。要恢复「上次那一行」，先 `register` 行节点——别指望 `debugLabel` 自己会进表。
- **整行是行内唯一主焦点**（`track_row.dart`）：OK 播放、长按 OK / MORE 才进歌曲菜单。心形是次级：只有 `→` 进得去；心形 `←` 回整行，心形 `↑/↓` 回**相邻行的整行节点**。
  - ⚠️ 心形每行在同一 x 上，不给 `nextUp/nextDown` 时框架按「几何最近」把它接到**下一行的心形**，焦点会沿着右侧一列心形滑到底（「心形纵列」）。测试 `test/focus_topology_test.dart` 守着这条。
- **Mini Player**：`←/→` 只在 5 项内循环；`↑` = 回正文（`StageFocus` 记的「最近内容焦点」，由 Shell 的 `_onGlobalFocusChanged` 更新）；`↓` 指回自身；「队列 / 更多」按 OK 才展开 C 层毛玻璃小菜单，打开后 BACK 只关菜单并把焦点还给打开它的键。
- 列表第一行 `↑` → 页头主操作；最后一行 `↓` → Mini 封面（`StageFocusScope` 向下暴露 `miniCover`）。
- 行节点池 `TrackRowFocus`（`track_row.dart`）**按下标建节点**，不跟 guid 走：曲库同步推进往头部插新歌时，焦点留在同屏位置。
- BACK：全 App **只在 `app_shell.dart` 注册一个 `PopScope`**（`canPop` 是所有注册者的与运算，嵌套注册会让多层同时响应）。裁决顺序：播放页 → 队列面板 → Mini 次级菜单（靠 `GlobalKey<MiniPlayerState>.isExtraOpen` 上抛）→ 概览详情 → 回首页。
- **隐藏 / 透明控件不得可聚焦**：用 `ExcludeFocus` / `canRequestFocus: false` / 直接不挂树。覆盖层（播放页 / 队列面板）必须把底下的列表 `ExcludeFocus`。
- **`TvFocus._dispatch` 必须判 `target.context != null`**：节点当帧不在树上（列表下一行还在缓存区外）时 `requestFocus()` 是空操作，必须返回 `ignored` 交框架兜底——返回 `handled` 的表现就是「按了 ↓ 没反应」。

一切可聚焦控件只用 `TvFocus` + `TvFocusRing`，不要用 `ElevatedButton` / `IconButton` 等自带焦点节点的控件。
`Slider` 要包 `ExcludeFocus`（进度行整行一个节点：←/→ 是 ±5s，OK 是播放暂停）。

### 3.4 歌词（`repositories/lyric_repository.dart`）

三段式：**NAS 歌词 → lrclib 在线兜底（9s 超时，免密钥）→ 空歌词**。
NAS 返回占位符（`♪` 等）不算有效歌词，必须触发在线兜底。在线匹配有阈值（`OnlineLyricMatcher`），候选交用户选——**手选结果持久化尚未实现**（已标为已知缺口，见 §7）。

---

## 4. 铁律（改坏了质量门会红，或者真机会炸）

**流程类**
1. `flutter analyze` 必须 **0 issue**：连 `info` 级别也判失败（仓库 `analysis_options.yaml` 扩了 flutter_lints）。不许 `continue-on-error`、不许删/跳过测试、不许放宽 lint。基线是 628 个用例全绿、0 warning/0 info。
2. 本机无 Flutter 时：先 `python tools/precheck/dart_syntax_precheck.py lib test`（只拦语法/括号/枚举分号，**不替代** analyze），再靠 CI / 构建机跑真门。
3. 推送前 `git fetch origin main && git rebase`。CI 机器人会往 `main` 追一条 `ci: diagnostics for run <id>`（只改 `ci-logs/`），直接 push 会被拒。
4. 一次只让一轮 CI 跑（CI 自己提交 ci-logs 用的是裸 push，两轮并发收尾会互相 non-fast-forward 判败）。
5. 改版本号要同步三处：`lib/core/branding.dart`（`kAppVersion` / `kAppVersionCode`）、`pubspec.yaml`（`version:`），以及构建机的 `build.sh` 默认值（仓库外）。

**布局类（真机上会静默裁字或溢出）**
6. 逻辑视口按 **960×540** 设计（1080p 面板常见 dpr 2.0 → 1920×1080；4K 原生 dpr 4.0 → 960×540）；别按 1920 设计。
7. **固定高度行里的每个 `Text` 都要显式 `height`**（M3 默认 `height: 1.43`，不写会把 `RenderFlex` 撑爆；release 下溢出是**静默裁切**）。`字号 × height` 尽量凑整数，并留 ≥2px slack。
8. `context.select/read` **不能写在 `LayoutBuilder` 的 builder 里**（debug 直接断言炸）→ 把订阅块抽成独立子 Widget。
9. 会「不返回」的异步一律硬超时；`Timer.periodic` 必须 `cancel`；`dispose` 后不许 `notifyListeners`。

**安全类**
10. 凭据只存 `SecureStore`（密码只存 sha256），日志强制脱敏；**真实内网 IP / 密码 / Token 不进仓库、不进日志**。提交前自扫：
    `grep -rInE "192\.168\.[0-9.]+|10\.[0-9]+\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.[0-9.]+" --exclude-dir=.git .`
11. 自签 HTTPS 豁免只对用户明确配置的那台主机生效，不许全局关 TLS 校验。
12. 下列东西**不许动**（动了老用户覆盖安装 / 已存数据就废）：`applicationId`、`feiniu/boot` 原生通道名、`feiniu.*` 存储键、NAS API 路径与参数（`docs/fnOS_API_真实契约.md` 是契约）、`Track.guid` 作为身份的口径。

---

## 5. 验证与交付

```
本地提交 ──push main──▶ GitHub Actions「Phase1 CI」
                          ① pub get → ② flutter analyze → ③ flutter test（任一挂即红）
                          ④ 生成 7 个诊断 APK 变体 A..G（tools/diag/make_variant.py）
                          ⑤ Windows 探针 fnos_api_probe.exe
                          ⑥ ci-logs/ 回写（analyze.log / test.log / diag-matrix.log / meta.txt）
APK 交付 ──▶ 局域网 NAS 容器跑 build.sh（analyze + test + build apk --release）
             产物：feiniu_music_<CHANNEL>_<shortsha>.apk（指针/命令见 本机环境与发版通道.md）
```

- **判断「这轮过没过」**：看 `ci-logs/analyze.log` 最后一行是否 `No issues found!`，`ci-logs/test.log` 是否 `All tests passed!`。
- **APK 的身份**：`build.sh` 把 `APP_VERSION / APP_VERSION_CODE / BUILD_SHA / BUILD_CHANNEL / BUILD_TIME` 注入为 `--dart-define`，装机后在**诊断页**能看到。`BUILD_INFO.txt` 的 `built_from_sha` 要对得上仓库里真实存在的提交（CI 机器人会追加提交，所以 `main` HEAD 往往不是那个 sha，别拿 HEAD 比）。
- 诊断 APK A..G：唯一差别是构建配置（渲染后端 / 插件注册 / 构建类型），**G = 默认后端 + release，是正式候选**。2026-10-03 实机已收口，A/B/C/D 对照价值下降，平时只需要 G。
- 版本/发布流水线：`publish-diag.yml` 只搬运不重建，往孤儿分支 `release` 推；触发方式是 `git push --force origin main:publish-diag`，**必须等那一轮 CI 成功之后**再推。

---

## 6. 真机上踩过的坑（症状 → 原因 → 处理）

| 症状 | 原因 | 处理 |
|---|---|---|
| 点开就**纯黑屏 / 闪退**，连报错都没有 | 旧 `main()` 在 `runApp` 前 `await` `audio_service` 初始化 + Keystore 恢复，电视上这两步会永久挂起 | 同步 `runApp` + 引导页分步超时降级 + `BootLog` 落盘 + `runZonedGuarded`（`lib/main.dart` 首段注释） |
| `MediaSession` 不工作 / 通知栏没内容 | 类名写错 | Manifest 必须是 `com.ryanheise.audioservice.AudioService` + `MediaButtonReceiver`；`MainActivity extends AudioServiceActivity` |
| 界面显示 B、耳朵里还在放 A | `await player.play()` 会挂到播完，阻塞串行加载链 | `PlaybackLauncher` 立即返回 + 会话号丢弃过期异常（`lib/playback/play_launcher.dart`） |
| 列表「按了 ↓ 没反应」 | 目标节点当帧不在树上（还在缓存区外），`requestFocus()` 空操作却返回了 `handled` | `TvFocus._dispatch` 判 `context != null`，否则返回 `ignored` |
| 焦点沿右侧心形一列滑到底 | 心形同 x，框架几何就近把心形接到下一行心形 | 行的 `nextUp/nextDown` 显式指到相邻**整行**节点（`track_row.dart`） |
| 「最近添加」进来焦点在收藏/导航上 | `_goStage` 一律请求导航节点 | 页面登记默认焦点 `StageFocus.registerDefault`（DEV3） |
| 焦点有时到上一行、有时到下一行 | 列表滚动中框架用**当前 rect** 算最近，滚动未稳时落点漂移 | 相邻行节点显式传入，不交给几何搜索 |
| TV 表单里方向键乱跑 / 掉进错误信息出不来 | ① `DirectionalFocusIntent.ignoreTextFields` 默认 true；② `SelectableText` 也会建可聚焦节点 | 表单用 `_formChain` + 页面根 `Focus.onKeyEvent` 显式分发；错误详情用 `Text`（见 `login_page.dart`） |
| 系统输入法弹出后方向键失灵 | Android 先把方向键给 IME，App 收不到 KeyEvent（物理限制） | 提供应用内键盘（`tv_keyboard.dart`）与 `onAdvance/onRetreat`；IME 路径只能用「完成」触发 `onSubmitted` |
| 歌词在 4K 电视上卡 | 全尺寸实时模糊 | 192px 副本模糊 + `RepaintBoundary` 缓存 |
| 某分辨率/字体缩放下文字被裁 | 固定高度行没写 `Text.height`，或 `字号×height` 不是整数 | 见 §4-6/7；`player_layout_test.dart` 有 `_dumpOverflowingRows` 可直接打印溢出行 |
| 测试里 `find.text` 找到 2 个 | `TextField` 的 hint 与回填值相同，`EditableText` 也算了文本 | 输入框内容断言用 `tester.widget<TextField>(...).controller!.text` |
| 测试卡满 10 分钟超时 | `testWidgets` 里 `await Future.delayed` / `pumpEventQueue`（假时钟） | 起真异步用 `tester.runAsync`；测试显式 `timeout: 45s` |

---

## 7. 待办 / 已知缺口（按优先级）

1. **真机回归 DEV2 + DEV3（P0，因为三轮都没上过真机）**。电视 ADB 5555 常关，需人工装 APK 后逐项看：
   - DEV3 焦点（对应任务书 Case A–I）：A 进「最近添加」首焦点 = 第一首整行；B ↓/↑ 逐行；C 第一行 ↑ 到页头「加入播放队列」；D 最后一行 ↓ 到 Mini 封面；E Mini ↑ 回正文且**不弹**次级栏；F Mini ←/→ 只在 5 项内；G 未展开时找不到 `extra.*`；H 行 → 心形 → 心形 ↓ 到**下一行整行**不是下一个心形；I 次级菜单 OK 开 / BACK 只关菜单并还焦点给打开它的键；BACK 焦点恢复（首页回「最近添加」卡能回；Track 3 回原来那行**目前不支持**，见上）。
   - DEV2 登录页：A 全新进入 ↓ 依次 地址→用户名→密码→记住密码→连接并登录；B 登录成功后重开地址自动填且初始焦点在用户名；C 密码框 ↓ 到底键盘收起并落到「记住密码」；D IME「完成」同落「记住密码」；E 地址留空点登录 → 提示「请输入 NAS 地址」焦点回地址；F 重开直接进首页。
   - 顺手核对诊断页构建身份 = `v0.3.2 (5) · 301919f · DEV3`（显示 `unknown` = dart-define 没进包）。
   - ⚠️ **已知缺口（别误以为已实现）**：`StageFocus.focusLabel()` 的标签表只含**显式 `register()` 过的节点**——目前只有首页 4 张卡（`home.roam / fav / recent / added`，见 `home_page.dart:123`）。列表页只 `registerDefault` 了第一行，所以「Track 3 → BACK → 再进」会落回第一行而不是 Track 3（`_stageLastLabel` 存了 `list.row.3` 但查不到）。要补：让列表页把每个行节点 `register()` 进 `StageFocus`，或在 Shell 按 stage 存行号；**不要改 `TrackRowFocus` 按下标记节点的语义**。
2. **在线歌词「手选候选」的结果持久化**（未实现，选完下次又回自动匹配）。注意别把候选结果写进 `SecureStore`——它不是凭据；可放 `CatalogueStore` 一类本机状态。
3. **README 与 `本机验证清单.md` 已过时**（还写着 Phase 1 的「沙箱无 SDK、BLOCKED」）。有空改成指向本文件；本文件优先。
4. `docs/` 里的 V3/V4/V5 改版说明是 UI 2.0 之前的历史阶段，**描述的是旧行为**（尤其 V5 的 Mini Player 次级层设计已被 DEV3 取代：现在次级栏只能由「队列/更多」OK 打开、方向键从不展开）。看实现以代码为准。
5. 7 个诊断 APK 变体（A–F）已不再需要，但流水线还在产；清理属于优化、非必须。
6. 真机实测数据（帧率、内存）从未采集；每轮 APK 体积稳定在 ~44.1 MB。

---

## 8. 文档索引（哪些信、哪些只当历史）

| 文件 | 状态 | 内容 |
|---|---|---|
| `docs/fnOS_API_真实契约.md` | ✅ **准，改服务端交互必读** | 9 个接口的真实参数/返回/错误码（与实机核对过） |
| `docs/代码核对材料.md` | ✅ 架构与关键实现对照 | 各模块「为什么这么写」 |
| `docs/tv_black_screen_fix.md` | ✅ 历史事故复盘 | 黑屏根因与引导页设计 |
| `docs/布局分辨率核对_4K与电视逻辑视口.md` | ✅ | 逻辑视口/DPR/安全区/字体缩放口径 |
| `docs/fnos_api_verified.md` / `phase1_test_report.md` | ⚠️ 历史 | Phase 1 验证记录，现状已远超 |
| `docs/V3_… / V4_… / V5_…` | ⚠️ **历史，行为已变** | UI 2.0 之前的改版说明（见 §7-4） |
| `docs/tv_renderer_ab_test.md` / `tv_login_connectivity.md` | ⚠️ 历史 | 渲染后端 A/B、登录连通性排查记录 |
| `docs/HANDOFF.md`（本文件） | ✅ 当前 | 现状 + 铁律 + 坑 |
| 仓库外 `feiniu_tv_music_UI2.0-DEV{1,2,3}_交付说明.md` | ✅ 当前 | UI 2.0 三轮的交付记录（含真机核对表） |

---

## 9. 常见任务配方（少走弯路）

- **加一页/一个舞台**：`shell_stage.dart` 加枚举（同步 `app_shell.dart` 的 `_navItems/_navStages` 映射）→ `ui/pages/` 新建页 → 在 `_buildStage()` 分支里返回它 → 页面 `build` 里拿 `StageFocusScope.maybeOf(context)?.stage` 并 `registerDefault(第一个焦点节点)`。
- **加一行列表**：用 `TrackRow`，传 `focusNode: rows.at(i)`、`rowAbove / rowBelow`；页面持有 `TrackRowFocus` 并在 `dispose` 里释放；`registerDefault(rows.at(0))`。
- **加 Mini Player 主键**：**别直接加**。主链是固定 5 项（产品决策）；新功能走 C 层菜单（`extra.*`），在 `mini_player.dart` 的 `_extraOpen` 分支里挂节点，并在 `_ExtraBar` 加按钮。
- **加播放模式**：`playback/playback_control.dart` 的 `PlayMode` 枚举 + `playback_repository.dart` 里的切换函数 + 随机计划（以 guid 为身份）；`playback_mode_test.dart` 补用例。
- **接一个新音乐服务**：实现 `MusicServerProvider`（照 `servers/fnos` 的接口面），在 `app.dart` 换注入，别在 UI 里加分支。
- **改测试**：先看 `test/support/`（`fake_playback_engine` / `fake_music_repository` / `fake_secure_store`）；新增 `SecureStore` key 必须同步补 `fake_secure_store.dart` 的 override，否则在 `initState` 读存储的页面每个用例都炸。拆树用 `pumpWidget(SizedBox())`，断言私有 State 用 `dynamic` 访问（例如 `debugActiveIndex`）。
- **提交信息**：`fix(scope): 中文一句话（症状 → 原因）`，一轮一个主题；一次交付一个 commit 只干一件事。

---

## 10. 一句话交接

「**焦点是 TVs 端的命**：方向键只移焦点、隐藏的东西不能可聚焦、行是整行的、菜单只能 OK 开。
改任何页面先想清楚三件事：默认焦点是谁、↑↓←→ 各自去哪、BACK 回哪。其余部分（播放/歌词/登录/播放页）都有测试守着，改坏了跑一遍就知道。」
