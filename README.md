# Prolog 玩具 Prolog Toy

單檔網站（`index.html`，無外部相依）：Prolog 子集直譯器。

- 事實／規則編輯器 + 預設範例（家族樹、圖形路徑、串列、cut、階乘）
- 合一（unification，occurs check 可開關）、回溯搜尋（generator）
- SLD 解析追蹤逐步檢視（Call / Exit / Fail / Solution，縮排表深度）
- 查詢、下一個解、全部解；cut `!`、否定即失敗 `\+`、`is` 算術、比較、`findall`
- 內建程式庫 member/2、append/3

簡化（頁面已標示）：無 DCG / 模組 / assert-retract / 約束邏輯；搜尋有步數上限。

`window.__app` 暴露 `createSolver` / `query` / `parseProgram` / `unify` 供測試。僅供教育用途。
