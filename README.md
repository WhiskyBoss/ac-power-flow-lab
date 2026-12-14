# AC 潮流求解 AC Power Flow Lab

Newton–Raphson AC 潮流求解互動教學網站（單一 `index.html`，零外部相依）。

## 功能
- 3／4／5 節點範例系統（Slack／PV／PQ），π 型線路、Ybus 組裝
- 解析 Jacobian（∂P/∂θ、∂P/∂V、∂Q/∂θ、∂Q/∂V 四區塊）逐步組裝顯示
- 單步 Newton 迭代模式：觀察功率失配的二次收斂
- PV 節點無功越限自動切換為 PQ 並重解（節點型態切換）
- 負載倍率、PV 電壓設定、Qmax、線路電抗倍率可調；線路潮流、損耗、Slack 出力
- `window.__app` 暴露核心函數（solvePowerFlow / jacobian / newtonStep 等）供測試

## 免責聲明
非營利教育用途之教學模型，範例參數非真實電網。未含分接頭、補償投切與電壓崩潰延拓；不構成電力系統規劃或運轉建議，作者不對使用本工具所生之任何損失負責。
