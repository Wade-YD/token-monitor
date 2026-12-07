# backlog

> 缺陷/改进挂账。来源必填；未闭合区一屏可扫。闭合时移到文末「已闭合」。

## 未闭合

### P1（下轮升级前处理）

- [ ] **darwin：poll 会打掉 dock 表面的合法 click-through（forward）状态**
  - 来源：round 23 Oracle 验收 P1-2（2026-12-07，v0.101.0→v0.107.0）
  - 事实：`src/electron/edgeDock/controller.js:1496-1519` `ensureInputMatchesVisibility` 对一切「shown」
    表面每 tick 强制 `setIgnoreMouseEvents(false)`（Electron 分支无平台门控）；而 darwin 侧三处**合法** forward 态：
    rail 胶囊外（`syncRailPointer`，controller.js:534-538）、peek handle 模式（:504-507）、bubble
    （`src/electron/cardCanvas.js:28-31`）。被清掉后 sync 函数 mode 未变时 early-return 不重施
    （controller.js:535、cardCanvas.js:29）→ dock 表面透明边距开始吞本应穿透的点击；
    rail 模式翻转时还间歇打 `input restored` 日志。
  - 影响：darwin-only；Windows 不受影响（恢复走 koffi `clearMouseTransparent`，正确）。
  - 为什么不在 round 23 修：无 macOS 实机，不该盲改最敏感的输入路径。
  - 对策（二选一）：① `ensureInputMatchesVisibility` 加已知 forward 态豁免（查 `railPointerMode === 'forward'`
    时跳过 Electron 分支）；② sync 函数在 poll 里无条件重施 ignore 态。
  - 顺带：测试未覆盖该路径（FakeBrowserWindow 的 `isIgnoreMouseEvents` 默认 false），修复时补 vm 用例。

## 已闭合

（无）
