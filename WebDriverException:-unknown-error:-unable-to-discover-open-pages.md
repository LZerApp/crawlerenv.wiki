
# unknown error: unable to discover open pages
平常跑的好好的爬蟲
突然在某一天報出這樣的錯誤
原本一開始是以為chrome或是selenium的版本太舊
去官網確認後還是最新版的
也參考了網路上的解法為加入chrome_options.add_argument('–no-sandbox')
仍然沒有解決
因此猜測可能為上一個selenium的page還佔據著資源
將linode重新reboot一次後便恢復正常
而其發生原因為chrome.close()要改成chrome.quit()才能達到完全關閉的效果
參考網址：
https://www.lizenghai.com/archives/1016.html
https://www.itread01.com/content/1547168654.html
https://medium.com/hungys-blog/clear-linux-memory-cache-manually-90bec95ea003
