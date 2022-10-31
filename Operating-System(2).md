## 6.同步(Synchronization)  
### Race Condition  
Race Condition的概念可以想像成  
有一張雙人共用的提款卡，當兩個人同時提款和存款的時候，會發生一個狀況:  
假設目前提款卡餘額剩下1000，A、B兩人分別同時提款與存款:  
![race condition](https://github.com/OohelloworldoO/Note/blob/main/pictures/race%20condition.png)  
上面的例子，兩個工作同時存記憶體context switch的過程中，並不會即時更新記憶體的資料  
造成最後用舊的資料計算，產生錯誤的結果。  

### Critical Section  
從剛剛的問題出發，如果可以等A完成提款，再換B存款，就可以解決A，B同時提款資料沒有即時更新的問題  
Critical Section的作法是當有多個process要工作，同一時間若有一個process在Critical Section的話  
其他process不能進入，也就是說當A在提款的時候，B不能同時存款  