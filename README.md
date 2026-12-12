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

## 同一個控制器收到的數字會保留前導零嗎？

[CodeIgniter 3 路由文件](https://codeigniter.com/userguide3/general/routing.html)說明 `(:num)` 用來比對數字。再看本專案的 [Router.php](system/core/Router.php)，可以找到將 `:num` 轉換成 `[0-9]+` 的程式。

- `/007/a2` 符合自訂規則。`$1` 取得字串 `007`，[A2](application/controllers/A2.php) 直接將它串接到頁面文字，沒有轉成整數。
- `/7/a2` 進入相同方法，標題仍是 `a2 doc2`，但內文只有 `7`。
- `/A7/a2` 含有字母，無法匹配這條數字規則。最終如何回應，還要看其餘路由與預設分派流程。

這個比較也適合用來討論資料建模。若數字只是識別碼，轉成整數可能會失去原本的格式。
