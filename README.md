# CodeIgniter 數字路由練習

這個 [CodeIgniter 3.1.3](system/core/CodeIgniter.php) 範例示範如何將網址開頭的數字傳給不同控制器。固定第一段為 `42`，只改變最後一段，就能比較三個頁面的標題。

| 網址路徑 | 處理程式 | 標題欄位 |
| --- | --- | --- |
| `/42/a1` | [A1::phoneNum](application/controllers/A1.php) | `a1 doc1` |
| `/42/a2` | [A2::phoneNum](application/controllers/A2.php) | `a2 doc2` |
| `/42/a3` | [A3::phoneNum](application/controllers/A3.php) | `a3 doc3` |

## 從路由追到畫面

[路由設定](application/config/routes.php) 以 `(:num)` 擷取數字，再用 `$1` 傳給 `phoneNum`。三個控制器依序載入 [頁首](application/views/header.php)、[內容](application/views/body.php) 和 [頁尾](application/views/footer.php)。

上表假設已配置網址改寫，可對照 [.htaccess](.htaccess)。請使用虛構數字，在隔離環境閱讀或測試這份 2017 年的練習。

框架原有的 [說明文件](readme.rst) 與 [授權條款](license.txt) 另行保留。
