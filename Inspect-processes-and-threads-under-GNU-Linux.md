## License
Creative Commons BY-SA 3.0+

----------------------------------
於 GNU/Linux 作業系統底下可以用 pstree(1) 與 htop(1) 兩命令列介面工具觀察 processes 與其產生的 threads。

htop 為一個互動式的 process 觀測器（相對於傳統的 top 命令），同 Microsoft Windows 平台的「工作管理員」工具一樣可以察看、停止或強行中止目前運行的 process  
![](http://i.imgur.com/jSWLmNL.png)

按下 T 以樹狀方式瀏覽 process 的 fork 的關係  
![](http://i.imgur.com/LTP4zQz.png)

於設定(F2)→顯示選項中可以選擇顯示作業系統核心空間(kernel space)與使用者空間(user space/land)的 threads  
![](http://i.imgur.com/8YiNtHK.png)

pstree(1)(process-tree) 為利用圖像符號印出 process 樹狀結構的工具，我們可以使用 --show-parents <process id> 命令列參數要求只顯示 process 識別編號為 <process id> 的 process tree

方括號([])包覆的項目為重複的項目（以及重覆了幾次）
以曲括號({})包覆的項目為 thread  
![](http://i.imgur.com/zGtDjpa.png)  
開了一個新分頁後  
![](http://i.imgur.com/XfyDNOY.png)