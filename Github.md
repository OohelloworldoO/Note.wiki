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

#### 