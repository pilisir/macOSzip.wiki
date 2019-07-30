# macOS zip service

建立乾淨，且具備上層目錄的壓縮檔

## 功能
* 壓縮並排除 .DS_Store 及 __MACOSX 的檔案，建立乾淨的壓縮檔。
* 壓縮檔案或資料夾的同時，也將包含該檔案或資料夾從 ~/ (*username*) 開始的 **完整上層目錄**，壓縮完畢後，將壓所檔放到 ~/Documents (文件)資料夾下。
## 安裝
有兩個方法可以建立此服務：
##### 方法一: 複製然後貼上
(如果你的 macOS 不是正體中文語系，可能會遇到此方法打包出的檔案有編碼問題，請改用**方法二**的方式建立。)
1. 下載本服務的[最新版](https://github.com/pilisir/macOSzip/releases/latest/download/macOSzip.zip)，並解壓縮。
2. 將 __*./dist/Library/Services/*__  底下的 ZIP.workflow 及 ZIP with path.workflow 複製到 __*$USER/Library/Services/*__ 資料夾底下.  (若看不到隱藏資料夾，請先用 **[Shift] + [Command] + [.]**  打開。)
3. 完成！
##### 方法二: 自己建立 Automator 服務
1. 打開應用程式 **Automator** 。
2. 按下 **[Command] + [N]** 建立一個新文件，類型為 *快速動作*。
3. 選擇 __*動作 > 程式庫 > 檔案和資料夾 > 取得所選的 Finder 項目*__ ，並拖拉到右側為流程第一順位。
4. 選擇 __*動作 > 程式庫 > 工具程式 > 執行 Shell 工序指令*__ ，並拖拉到右側為流程第二順位。
5. 將 執行 Shell 工序指令 的 **傳遞輸入** 設為 **至 stdin**。
6. 複製本專案中 __*./src/zip.sh*__ 的程式碼, 並貼到 執行 Shell 工序指令 的內容。
7. 將整個流程最上方的 **工作流程接受目前的** 改為 **檔案或檔案夾**。
8. 按下 **[Command] + [S]** 儲存，並命名為 **ZIP**。 
9. 完成 !
10. 重複步驟 1-9 並將步驟 6 中的檔案改為 __*./src/zip_with_path.sh*__ ，並於儲存時，命名為 **ZIP With Path**。

## 開始使用
1. 在 Finder 上選要壓縮的取檔案或資料夾，開啟選單，並選擇服務中的 **ZIP** (或 **ZIP with path**)。
2. 就這樣！
![context menu](https://github.com/pilisir/macOSzip/blob/master/doc/image/contextmenu.png)

## 強烈建議設定熱鍵
* 到 系統偏好設定 的 鍵盤 中，設定熱鍵來呼叫服務，可以讓整個操作變得更簡單。
* 推薦使用 **[Control] + [Command] + [Z]** 這組熱鍵， Z 代表 Zip。路徑壓縮則推薦使用 **[Control] + [Command] + [P]** 這組熱鍵， P 代表 zip with Path。
* [熱鍵設定教學](https://apple.stackexchange.com/questions/43998/how-do-i-assign-a-keyboard-shortcut-to-a-service-in-os-x)

## FYI
* 若要打包的資料夾或檔案，已經放在 ~/Documents 底下，則使用 **ZIP with path** 上層目錄時，不會包含到 ~/Documents 以上的資料夾。
* 你可以自行修訂變數 **destDir**，控制 **Zip with path** 這項服務要將壓縮好的檔案放到哪個資料夾去。
* 沒有在 High Sierra 以下的版本測過。
* 程式寫得不夠精簡，請多指教。

## 授權
MIT License

## 鼓勵我
* 如果你喜歡這個專案，歡迎你按下 Star。
* 或是你可以贊助我\
[PayPal](https://www.paypal.me/pilisir/0.99usd)\
[OPay(歐付寶)](https://p.opay.tw/unUun)

## 參考
* https://grahamrpugh.com/2017/01/07/application-to-run-shell-commands-with-admin-rights.html
* https://stackoverflow.com/questions/39932522/applescript-how-to-get-full-path-of-the-current-finder-window-open