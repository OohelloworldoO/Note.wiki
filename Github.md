如果是自己的專案，gihub強制要用ssh才能回推  
https只能下載不能上傳  
下載:git clone + 網址  

### 回推:  
git init 創建目錄
git status 會看到那些檔案被修改、新增  
git add +檔案名稱/*.檔案格式/ .(表示全部檔案)     
git commit -m "填寫版本資訊"  --備註      
git branch / git checkout 看現在的分支  
git push origin +現在的分支       

### 新增/切換分支:  
git checkout -b +名稱  
 
### 合併專案:  
在你要合併的專案下  
git merge + 想要合併的專案分支    

### 與遠端版本同步:  
git pull origin + 分支  
  
### 設定git使用者名稱和信箱  
* git config --global user.name "ur user name"  
* git config --global user.email "ur user email" 
 
### 查看設定  
* git config --list 
  
### git pull error  
<pre>
error: Your local changes to the following files would be overwritten by merge:  
        .vscode/  
Please commit your changes or stash them before you merge.  
</code></pre>
 
 * method 1: when you want merge:  

<pre>
git checkout -f donor-branch   # replace bothersome files with tracked versions
git checkout receiving-branch  # tracked bothersome files disappear
git merge donor-branch         # merge works
</code></pre>
  

 * method 2: when you want to pull:  
<pre>
git fetch
git checkout -f origin/mybranch   # replace bothersome files with tracked versions
git checkout mybranch             # tracked bothersome files disappear
git pull origin/mybranch          # pull works
</code></pre>

 * 強制蓋過本地端  
`  
git reset --hard FETCH_HEAD  
git pull origin + 分支  
`  

[建立表格](https://hackmd.io/c/tutorials-tw/%2Fs%2Fhow-to-create-table-tw)  
### git上的三種工作流程  
#### 工作流程  
 * GitFlow  
 * Github flow  
 * GitLab flow  

#### GitFlow  
目的:主要是規範一個工作流程，使開發團隊遵守branch的commit規則  
讓最後合併時不容易出題，並簡化整個流程圖，讓開發團隊不必自己研究一個新的流程  

![GitFlow](https://github.com/OohelloworldoO/Note/blob/main/pictures/GitFlow.png)

#### Master  
主要呈現給客戶的產品版本，確保每個版本都要可以執行  
這個分支的來源只能從別的分支合併過來，開發者不會直接commit到這個分支  
因為是穩定版，通常會在這分支上有版本編號  

#### Develop  
這個分支是所有開發的基礎分支，當需要新增功能時  
會新增feature分支，開發完後再合併回Develop  

#### Hotfix  
當master有Bug時，會緊急產生hotfix的分支修復  
修完後再合併回master，也同時會合併到Develop分支  
為何要合併到Develop呢?因為不這樣做，當Develop就會有此Bug  

#### Release  
當認為Develop分支夠成熟了，就可以把Develop分支合併到Release分支  
在這邊進行算是上線前的最後測試，測試完成後，Release分支將會同時合併到Master以及Develop這兩個分支上  
Master分支是上線版本，而合併回Develop分支的目的，是因為可能在Release，分支上還會側道並修正一些問題  
所以需要跟Develop分支同步，免得之後的版本又再度出現同樣的問題  

#### Feature  
當要開始新增功能時，就是使用Feature分支的時候，Feature分支都是從Develop分支來的  
完成後會再並回Develop分支  

容易遭遇的問題:多個Feature合併時容易遇到衝突，顧Feature branch的功能最好切越小越好  
並且縮短開發時程，降低衝突機率  

### Markdown語法  
https://markdown.tw/#precode  


參考資料來源:  
https://medium.com/i-think-so-i-live/git%E4%B8%8A%E7%9A%84%E4%B8%89%E7%A8%AE%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B-10f4f915167e  
https://stackoverflow.com/questions/17404316/the-following-untracked-working-tree-files-would-be-overwritten-by-merge-but-i