# 兩種下載遠端建立好的檔案的方式

使用 Git 下載遠端建立的檔案分為兩種方式。一種是

`git clone xxx`

其中 xxx 為專案名稱，在本專案中為 git@github.com:PeterWolf-tw/ESOE-CS101-2015.git，通常只有在第一次下載整個專案時使用。另一種方式則為

`git pull`

這是只抓取專案中「更新」的部份。通常在專案建立以後的第二次及之後使用。

以下先說明第一種方式：

1.啟動瀏覽器，登入你的 Github 帳號。並從右下角的專案連結進入 ESOE-CS101-2015 的專案裡：
![](https://raw.githubusercontent.com/PeterWolf-tw/ESOE-CS101-2015/master/wiki_image/GitHub%20-%20Google%20Chrome_00%3A17%3A34.png)

2.順利進入專案頁面後，應該長得像下圖的樣子。請找到右下角的 ssh 位址，並複製起來：
![](https://raw.githubusercontent.com/PeterWolf-tw/ESOE-CS101-2015/master/wiki_image/PeterWolf-tw-ESOE-CS101-2015%20-%20Google%20Chrome_00%3A17%3A50.png)

3.啟動 Git Shell![](https://lh5.googleusercontent.com/FIAeHrqPDBkdnJhsxVG8x4kg3IwYczxLILEUNHCOj0JieFmuy1wNVPYxQsOGdI4a0vxp53dVISVs9zRHbVdA95cShdHJwQixGK0y3Z03O3I3ZbDYEacKMF1Z_26SCTqYYnCU90sSAy1CrqFnOL41AoKnXi7f5ZBpHbTy1CQYIRCe8rhvaJBR9STGgnLarhAgG1YTKAyzYIPRfz3V-JUVnXuUEPUbwqCcbXVMf4j_ViyPNRdqK8kLuml2rqakD0FQht96fs3JOJNryr6cOaakq8IhmSQZuwXJU1Z3cnqBcPNG2S3DhvQ95Fwr7Z2eloC0whr-xqtyu1cgxU_w0sFEHklhj5FJY3KZ-8JlDPUtV5WQc2fGV0ybkHYeoRFRYqUCaYvDugSvpTp7CtwqHDtsn68d1lB7syxEdaEcxRAjmgaBss-YUk3X6_MCUgkazgiSdQJVvqtvx0XhkHogEUoGkLBURohCPi38NrWCHud84yNv8nEhDRs6rUFkkWdc9cO6DJGNrKnoY-73dngUKki9Ev6QZMmj=s84-w69-h84-no)，輸入指令

`git clone git@github.com:PeterWolf-tw/ESOE-CS101-2015.git`

將遠端主機上的 ESOE-CS101-2015 專案的內容下載一份下來。你接著可以用 dir 來看一下目前的目錄下是不是多了一個叫 ESOE-CS101-2015 的目錄：

![](https://lh6.googleusercontent.com/Xyeu9ta8-Co9sUBOIOy0GqTqEpVLyMIOqqPSiFtJIcAQ6_JmWOGuXNN6RCgbt7p6PDT0x9eXDBYbMwlyAQAza3zuZUZVddmBxYryKlMJwJ-U4goimmC20U0ooNapUTYpGXTq66XkNWPy-VUxqT8FRb0cVGpzi2fzZ0MAwQlgpZstlNhbBVp9LHR9Ied3hlYX87KRO1HrQGv5G29H1PT6o8GhrEX7ZXZG-07o6sAqpK0Nlo5G0UosD_thWWDs5iyQ2e_dLLFe3b1TIsEa0-U5egX4FWL6FhbD9zld04ySl5-uRF90jQ9KeT63am2TUW4L5ZXfsGv5cEAshK7pAFyQdfSbHvZWubrFsNpE9HOlpyKs1zsTRS2CajRN2_dZJUIi5uuYfhZVGqTb1RkFBEQMTT4sjexOkXkTsNqazSWUQeLyVIJqRm-1eueF45g2kLJwzs8QrWCvK1d7EJMbkdd-kpcrndsTOKlKJONcA4eQVhYvxYNAwzhQKXNVCH-W021dI7copdYkZ_zk1OhzJRbTTOTPynod=s1032-w1032-h458-no)

4.你可以依 ReadMe.txt 內容所描述的原則，新建一個你自己的檔案，檔名為「學號_test.py」。此處先以 ReadMe.txt 為例。我先利用文字編輯器編寫 ReadMe.txt 的內容後，在 Git Shell 中，輸入以下三個步驟的指令：

`git add Readme.txt`

表示要求 git 將 ReadMe.txt 檔案加入待上傳名單。

`git commit -m "新增一筆說明文件"`

表示將剛剛的 ReadMe.txt 檔案加上一個說明的註解。註解的文字內容是「新增一筆說明文件」。

最後

`git push`

表示將 ReadMe.txt 檔案上傳。

![](https://lh4.googleusercontent.com/QzfK0BOSXZ29mANmP-3ck_ONLvmzgA8Vk36Q7ygQmt0xscg67Y6-jAEi7Xe6DhZ4HzEUUP1tQOaZeJmeSomnjV1uAfme8FYIc2RZncp3Jj1l2k6F5hjDxAqVlik2lxH3RSphJSE_Ka3cm3yREpcGDz8LCWrbQe-CY0HTCGkwx68RBJuVg6bQyaG7Us25SSMRZp35vgY2LN60eARnQBxihaOZTeXeURDE8dr3ia4kTX12Xyc7jL-rvgOae9VRfNDaX2seKaiCD_dlThROUyg_UbJEUpFKD4cMXxjL5I3L1yotLIO2-2UfGu8lfJXV5jO5qKC1WR5Luwwz-SxORaTkhBAJ0Kl7jhjdMsRM_wVw6E89WvXC0fSy1jjBHx-OeW1sbOrES-mLiBQ_pPEq1heGk2DcWfruhvh54xjgHjJMf9SwDYcPb2DA0w-XcobWw4jJ-vFMRLc9L52dOvvnpWXAKb4tST1mhylBuNQUaC6ocdgXETdo0yDdoL2ZmgZV7syGDJpf2aFhpKxtmZwWapGcCjiwrhZa=s1040-w1040-h501-no)