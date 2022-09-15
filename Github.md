如果是自己的專案，gihub強制要用ssh才能回推  
https只能下載不能上傳  
下載:git clone + 網址  

### 回推:  
git status 會看到那些檔案被修改、新增  
git add +檔案名稱 或是 *.py    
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
  

忘記的話看老師的影片 https://www.facebook.com/ccckmit/videos/781852066355844/?idorvanity=266037214366597   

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