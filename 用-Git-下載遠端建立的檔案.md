# 兩種下載遠端建立好的檔案的方式

使用 Git 下載遠端建立的檔案分為兩種方式。一種是

`git clone xxx`

其中 xxx 為專案名稱，在本專案中為 git@github.com:PeterWolf-tw/ESOE-CS101-2015.git，通常只有在第一次下載整個專案時使用。另一種方式則為

`git pull`

這是只抓取專案中「更新」的部份。通常在專案建立以後的第二次及之後使用。

以下先說明第一種方式：

1.啟動瀏覽器，登入你的 Github 帳號。並從右下角的專案連結進入 ESOE-CS101-2015 的專案裡：
![](https://raw.githubusercontent.com/PeterWolf-tw/img/master/GitHub%20-%20Google%20Chrome_00%3A17%3A34.png)

2.順利進入專案頁面後，應該長得像下圖的樣子。請找到右下角的 ssh 位址，並複製起來：
![](https://raw.githubusercontent.com/PeterWolf-tw/img/master/PeterWolf-tw-ESOE-CS101-2015%20-%20Google%20Chrome_00%3A17%3A50.png)

3.啟動 Git Shell![](https://raw.githubusercontent.com/PeterWolf-tw/img/master/%E6%93%B7%E5%8F%96%E9%81%B8%E5%8F%96%E5%8D%80%E5%9F%9F_00%3A32%3A34.png)，輸入指令

`git clone git@github.com:PeterWolf-tw/ESOE-CS101-2015.git`

將遠端主機上的 ESOE-CS101-2015 專案的內容下載一份下來。你接著可以用 dir 來看一下目前的目錄下是不是多了一個叫 ESOE-CS101-2015 的目錄：

![](https://raw.githubusercontent.com/PeterWolf-tw/img/master/%E6%93%B7%E5%8F%96%E9%81%B8%E5%8F%96%E5%8D%80%E5%9F%9F_00%3A32%3A47.png)

4.你可以依 ReadMe.txt 內容所描述的原則，新建一個你自己的檔案，檔名為「學號_test.py」。需特別注意的是，這個「學號_test.py」的檔案，必需放在你的電腦中 ESOE-CS101-2015 專案目錄內。如果你是在別的目錄下新建這個「學號_test.py」的檔案，別忘了先將它移到你的電腦中 ESOE-CS101-2015 專案目錄內。
![](https://raw.githubusercontent.com/PeterWolf-tw/img/master/HOWTO_movefiles.png)

以下先以 ReadMe.txt 為例。我先利用文字編輯器編寫 ReadMe.txt 的內容後，在 Git Shell 中，輸入以下三個步驟的指令：

`git add Readme.txt`

表示要求 git 將 ReadMe.txt 檔案加入待上傳名單。

`git commit -m "新增一筆說明文件"`

表示將剛剛的 ReadMe.txt 檔案加上一個說明的註解。註解的文字內容是「新增一筆說明文件」。

最後

`git push`

表示將 ReadMe.txt 檔案上傳。

![](https://raw.githubusercontent.com/PeterWolf-tw/img/master/%E6%93%B7%E5%8F%96%E9%81%B8%E5%8F%96%E5%8D%80%E5%9F%9F_00%3A46%3A39.png)