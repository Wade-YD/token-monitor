# backlog

> 缺陷/改进挂账。来源必填；未闭合区一屏可扫。闭合时移到文末「已闭合」。

## 未闭合

### P1（macOS 发版前必修；Windows 交付不阻塞）

- [ ] **darwin：poll 会打掉 dock 表面的合法 click-through（forward）状态**
  - 来源：round 23 Oracle 验收 P1-2（2026-12-07，v0.101.0→v0.107.0）；round 24 Oracle 复核仍未闭合
  - 事实：`src/electron/edgeDock/controller.js` 的 `ensureInputMatchesVisibility` 对一切「shown」
    表面每 tick 强制 `setIgnoreMouseEvents(false)`（Electron 分支无平台门控）；而 darwin 侧三处**合法** forward 态：
    rail 胶囊外（`syncRailPointer`）、peek handle 模式、bubble（`src/electron/cardCanvas.js`）。
    被清掉后 sync 函数 mode 未变时 early-return 不重施 → dock 表面透明边距开始吞本应穿透的点击；
    rail 模式翻转时还间歇打 `input restored` 日志。
  - 影响：**darwin-only**；Windows 不受影响（恢复走 koffi `clearMouseTransparent`，正确）。
  - 放行理由（round 24 明确）：产品只交付 Windows；无 macOS 实机时盲改最敏感的输入路径风险高于收益。
    **触发条件：任何 macOS 构建/发版之前必须修**，或在 macOS 实机上验证该路径后再放行。
  - 对策（二选一）：① `ensureInputMatchesVisibility` 加已知 forward 态豁免（查 `railPointerMode === 'forward'`
    时跳过 Electron 分支）；② sync 函数在 poll 里无条件重施 ignore 态。
  - 顺带：测试未覆盖该路径（FakeBrowserWindow 的 `isIgnoreMouseEvents` 默认 false），修复时补 vm 用例。

### P2（顺手项）

- [ ] **topmost 扫描缺节流**（round 24 Oracle P2-1）
  - 每个 dock 的 poll（90ms）各跑一遍全量 `FindWindowExW`（含 includeHidden 第二遍）；3 屏 ≈ 每 90ms 六次遍历。
    `SetWindowPos(HWND_TOPMOST)` 跨显示器无实际意义；`lastHwndKey` 模块级争写只影响日志。
    建议 100ms 节流，非功能问题。
- [ ] **长按 ≥~420ms 会重新 arm 回放一次 mousePressed**（round 24 Oracle P2-2，预存非本轮）
  - 健康页面 + 按住不放时，300ms ack 新鲜窗过期 → 再过 120ms 等待 → 再注入一次。实测无害
    （rail 拖拽有 `|| gesture` 守卫；`activateOnPress` 两个消费者一个幂等一个有 mode 守卫），
    但建议记「按住期间不重新 arm」。
- [ ] **6 个死 locale key**（round 24 Oracle P2-4）
  - `settings.startup.title`、`settings.views.configure{Home,Limits,Trend,Project,Session}` 在
    v0.107.0/v0.109.0 上游均 0 命中、HEAD 代码引用 0（仅 i18n.js 内）。轮 18 的「replay 丢了」判断已被推翻
    ——上游早已删除。i18n parity 测试只查 locale 间一致，查不出这类残留。清理时 7 locale 同步删。

## 已闭合

（无）
