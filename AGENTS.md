# AGENTS.md — 在这个仓库里干活前先读

XX音乐：飞牛 fnOS NAS 专用 **Android TV 音乐播放器**（Flutter，遥控器 D-pad 优先）。
当前版本 `0.3.2+5`（通道 `UI2.0-DEV3`，基线 `301919f`）。完整交接看 **`docs/HANDOFF.md`**。

## 起手三件事

1. 读 `docs/HANDOFF.md` 的 §0（现状）、§4（铁律）、§6（真机踩过的坑）。
2. 改哪个文件，先读那个文件顶部的 `///` 类注释——本仓库用注释记录「为什么」，很多约束不是风格偏好，是事故复盘。
3. 别信 `README.md` 的「Phase 1 状态」和 `docs/V3|V4|V5_*.md` 里的交互描述：它们停在 UI 2.0 之前，行为已变。

## 验证（改完必须过）

```bash
# 1) 语法预检（任何机器都能跑；只拦语法/括号，不替代 analyze）
python tools/precheck/dart_syntax_precheck.py lib test

# 2) 真正的质量门（有 Flutter 3.47.6 的环境）：
flutter pub get && flutter analyze && flutter test
#    analyze 必须输出 "No issues found!"（info 级也算失败）
#    测试基线 628 个用例必须全绿
```

- 本机若没有 Flutter（`flutter --version` 失败）→ 不要硬凑；commit 后 push `main` 触发 GitHub Actions「Phase1 CI」，结果从 `ci-logs/analyze.log`、`ci-logs/test.log` 看（最后一行）。
- 不许 `continue-on-error`、不许删/跳过测试、不许放宽 `analysis_options.yaml`、不许 `// ignore:` 敷衍。
- 新增 `SecureStore` 存储键 → 必须同步补 `test/support/fake_secure_store.dart` 的 override。
- `testWidgets` 里禁止 `await Future.delayed` / `pumpEventQueue`（假时钟会挂满 10 分钟）→ 用 `tester.runAsync`；用例自带 `timeout: Timeout(Duration(seconds: 45))`；结束拆树 `pumpWidget(SizedBox())`。

## 推送纪律

- 推送前：`git fetch origin main && git rebase origin main`。CI 机器人会往 `main` 追加 `ci: diagnostics for run <id>`（只改 `ci-logs/`），不 rebase 必被拒。
- 同一时刻只让一轮 CI 跑（ci-logs 回写用的是裸 push，两轮并发会互相判败）。
- 一轮一个主题；提交信息：`fix(scope): 中文，症状 → 原因`。
- 版本号只有要出包时才动，三处同步：`lib/core/branding.dart`（`kAppVersion`/`kAppVersionCode`）、`pubspec.yaml`（`version:`）、构建机 `build.sh`（仓库外）。

## 不许动（会破坏老用户覆盖安装 / 已存数据 / 真机可用性）

- `applicationId`（`com.feiniu.tv.music`）、`feiniu/boot` 原生通道名、`feiniu.*` 存储键。
- NAS 接口路径/参数（契约见 `docs/fnOS_API_真实契约.md`）。
- `Track.guid` 作为身份的口径（队列、随机计划、历史都靠它）。
- `main()` 里 `runApp` 之前不得出现 `await`（黑屏事故）。
- 真实内网 IP / 密码 / token 不进仓库、不进日志；提交前跑一次 IP 扫描（见 HANDOFF §4-10）。
- 不引入新依赖、不重写主视觉/设计 token，除非用户明确要求。

## 焦点（TV 端的第一原则）

- **方向键只移焦点**；展开菜单/执行命令只绑 OK / 长按。绝不给方向键兼「展开面板」。
- 三层：内容层（默认）/ Mini 主控层 `mini.*`（固定 5 项）/ 次级层 `extra.*`（**只在展开时挂树**）。
- 列表：整行是唯一主焦点；行 `→` 才进心形，心形 `←` 回整行、`↑↓` 回**相邻行的整行**（否则会形成「心形纵列」）。相邻行节点显式传 `rowAbove/rowBelow`，不交给框架几何搜索。
- 进页面用 `StageFocus.registerDefault()` 声明本页第一焦点（列表页 = 第一首整行）。
- 隐藏/被覆盖的控件必须 `ExcludeFocus` / `canRequestFocus: false` / 不挂树。
- 只用 `TvFocus` + `TvFocusRing`；不要用 `ElevatedButton` / `IconButton`（自带焦点节点）。
- BACK 只在 `app_shell.dart` 的那个 `PopScope` 里裁决。

## 布局（会静默裁字）

- 逻辑视口按 **960×540** 设计；固定高度行里的每个 `Text` 必须显式 `height:`。
- `context.select/read` 不能写在 `LayoutBuilder` 的 builder 里。
- 异步可能不返回的 → 硬超时；`Timer.periodic` 必须 `cancel`。

## 现在该干什么

`docs/HANDOFF.md` §7「待办 / 已知缺口」：第一优先是 DEV2（登录页焦点）与 DEV3（焦点层级）的**真机回归清单**；其次在线歌词手选持久化、列表行焦点恢复（见 §7-1 的说明）。
