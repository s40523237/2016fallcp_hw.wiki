10/24

https://github.com/mdecourse/2016fallcpb

scite

變數開頭:英文或底線

頭尾三個單引號，中間變註解

<div id="container3"></div>

<script type="text/python3">
from browser import document, html
# 從 id=script1 程式區段取 data 變數
from script1 import data
container3 = document['container3']
data3 = open("./../w6_group.txt").read()
group = data3.splitlines()
# 希望將分組資料轉為學員數列, 令為變數名稱 result_g
result_g = []
# 已經註冊者數列設為 registered
registered = []
for line in group:
    # 去除每一行最後的空白成員
    sline = line.split(",")
    # 再將各組拆成個別組員後, 串成 result_g
    for m in sline:
        result_g.append(m)
    #container3 <= len(sline)
    #container3 <= html.BR()
#container3 <= len(result_g)
registered = data.splitlines()[:-1]
# 設法找出至今尚未分組的學員學號
not_in_group = [c for c in registered if c not in result_g]
#container3 <= len(registered) -len(result_g)
n = 1
for i in not_in_group:
    container3 <= "第"+str(n)+"位: "+ str(i)
    n = n + 1
    container3 <= html.BR()
'''

今日程式

'''
data3 = open("w6_group.txt").read()
'''
data3 = open("w6_list.txt").read()
print(data3)
'''
group = data3.splitlines()
#print(len(group))
result_g = []
registered = []
for line in group:
    #去除每一行最後的空白成員
    sline = line.split(",")
    #print(sline )
    #再將各組切成個別成員
    for m in sline:
        result_g.append(m)
print(result_g)

'''
registered = data.splitlines()[:-1]
'''

程式有放但是顯示不出來。而且這幾次電腦都出問題。
