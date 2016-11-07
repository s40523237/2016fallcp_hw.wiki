Welcome to the 2016fallcp_hw wiki!

40523237楊順全的計算機筆記

w1，w2

在虎尾騎車別騎太快，很容易發生車禍的。*3很重要。

設計系倉儲:https://github.com/mdecourse

為什麼我們需要到學校?  
1.我們需要同學，知道在一團隊的各式一切。
2.網路、書籍資料太多，學不完所以需要老師讓我們知道甚麼不用學。

自學能力(英文+知識) + 程式能力(邏輯+數學) + 想像能力(勇於挑戰) = 創造力

自學能力 - 自學能力是指一個人獨立學習的能力, 也是一個人獲取知識的能力. 

程式能力 - 利用工具安排規劃特定格式化流程的能力.

想像能力 - 因想而成像, 思令其成真之能力.

計算機程式語言 - 學習順序: Python3 -> Javascript -> C/C++ -> Java -> *

 利用 Brython-Server 架構 (主機), 執行 https://github.com/mdecourse/2016fallcp/blob/master/Python3Programs.txt

上課進度影片:http://chiamingyen.github.io/kmolab/blog/ji-suan-ji-cheng-shi-er.html

9/26，w4

這禮拜忘記打不記得ㄌ!>W<

shareX:https://getsharex.com/

2016fallcp 計算機程式課程 blog: http://chiamingyen.github.io/kmolab/blog/tag/2016fallcp.html

程式測試: http://8888.kmol.info

程式:https://github.com/mdecourse/2016fallcp/blob/master/Python3Programs.txt

10/3，w5

騎車別違規，在虎尾容易被抓呦。年終快到，警察求業績。

大家都不知道要幹嘛呢!

網擄加速呦:設定 → 顯示進階設定... → 網路，變更proxy設定 → Lan設定 → Proxy下面全打勾 → 位址:proxy.mde.tw連接阜:3128
《proxy，公用資料，OP》


突然發現原來http://www.driveplayer.com/    這個跟github也有關。
           →https://github.com/googledrive/drive-music-player#readme

如果要回憶過去課程就回去看影片ㄅ!

附網址:http://chiamingyen.github.io/kmolab/blog/ji-suan-ji-cheng-shi-er.html

shareX教學:http://manhua.lol/topic/11/sharex%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B

ShareX錄製視頻

path 影音存檔目錄(位置)

recording options 影音設備選定

shift+Print Scr 開始錄製/停止錄製

Zoomlt內建工具 (縮放螢幕、書寫版面)

C:\mde\ana2016fal\data\apps

Vimeo上傳視頻 (虎尾科大機械設計工程)

我習慣的下載地點:http://www.azofreeware.com/2014/08/sharex-portable.html

vimeo:https://vimeo.com/   用信箱登入

虎尾科大機械設計系:https://vimeo.com/user24079973

————————我是分隔線————————

在網路上建立自己的信譽。

規劃能力:網路很重要啊!
         →想想事務的解決方方法，發揮想像力。
          →自己能做到在發聲，別只會抱怨!!!!實力至上!

§設計者必須體貼使用者!!身為設計工程師的信條。

10/24

https://github.com/mdecourse/2016fallcpb

scite

變數開頭:英文或底線

頭尾三個單引號，中間變註解

11/7

git submodule 用法

git submodule add -b gh-pages repo-url local-path

表示要在當下的倉儲中的 gh-pages 分支中, 新增一個子模組, 其遠端倉儲位於 repo-url, 而近端則將此子模組放入 local-path 子目錄中

git submodule add 之後, 會新增 .gitmodules 模組設定檔, 而且在 .git/config 與 .git/modules 目錄下將分別註記新增子模組的設定, 且此子模組的設定對應版本將會存入 .git/modules/local-path/refs/heads/master 檔案中.

當某一 github 的倉儲已經內建子倉儲之後, 使用者利用 git clone repo-url local-dir 之後, git 會將遠端的資料放入近端的工作目錄中, 假如遠端的倉儲已經內建設為 gh-pages 分支, 則 git clone 將會取下 gh-pages 的分支資料.

由於 git clone 下的倉儲 .git/config 中並沒有 submodule 的對應資料, 必須利用 git submodule init 啟始這個子模組的對應資料, 然後若接著僅使用 git submodule update, 則 git 只會取下第1層子模組的資料, 而不會以遞迴方式取下所有子模組的子模組或更內層的資料, 必須利用 git submodule update --init --recursive, 才能同時在 .git/config 中啟始各子模組的設定, 並且以遞迴方式取下各子模組與子子模組項下的對應版本資料.

更新子模組對應版本

當使用者 git clone 帶有子模組設定的倉儲, git submodule update --init --recursive 只會取下設定當時註記在 .git/modules/local-path/refs/heads/master 中的對應版本資料.

假如子模組管理者希望更新所有的子模組到目前最新的版本, 則使用下列指令後, 進行提交推送:

git submodule foreach "(git checkout gh-pages; git pull)&"

計算機程式語言 - 學習順序: Python3 -> Javascript -> C/C++ -> Java -> *

Fork mdecourse

創建屬於自己的網站 s40523237.github.io

在http://8888.kmol.info 學習如何使用程式分組

2016fall cpa 計算機程式第四週利用 Brython 主機執行簡單的 print() 函式, 列出自己的 github 登入帳號 print("s40523210")

使用test.c-SciTE

from browser import document, html

從 id=script1 程式區段取 data 變數

from script1 import data container3 = document['container3'] data3 = open("./../w6_group.txt").read() group = data3.splitlines()

希望將分組資料轉為學員數列, 令為變數名稱 result_g

result_g = []

已經註冊者數列設為 registered

registered = [] for line in group: # 去除每一行最後的空白成員 sline = line.split(",") # 再將各組拆成個別組員後, 串成 result_g for m in sline: result_g.append(m) #container3 <= len(sline) #container3 <= html.BR()

container3 <= len(result_g)

registered = data.splitlines()[:-1]

設法找出至今尚未分組的學員學號

not_in_group = [c for c in registered if c not in result_g]

container3 <= len(registered) -len(result_g)

n = 1 for i in not_in_group: container3 <= "第"+str(n)+"位: "+ str(i) n = n + 1 container3 <= html.BR()

使用 Git：

各協同者的改版資料, 可以清楚展示. 各協同者可以在近端與遠端的整合運用下, 取得各版本的內容. 加上子模組的使用, 可以對子模組定版次, 符合機械設計產品開發應用. 儘早拋棄整個目錄複製備份, 以及多人共享無法明確辨別改版作者與附加內容的協同方式.

有copy10號的