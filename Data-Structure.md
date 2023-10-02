其他實作code在: https://github.com/OohelloworldoO/Alogorithm-DataStructure-practice  

### Selection Sort  
原理是反覆從未排序數列中找出最小值，將他與左邊的數做交換  
可以有兩種方式排序，**大到小 / 小到大**  
e.g:  
為排序數列中找到最小值的資料，和第一筆資料交換位置，再從剩下為排序的資料列中找到最小值  
和第二筆資料交換位置......   
 
40 30 60 50 20  
 
n=5  
第1回合在4個數中找最小值，找4次，n-1次  
20 30 60 50 40  

第2回合在3個數中找最小值，找3次，n-2次  
20 30 60 50 40

第3回合在2個數中找最小值，找2次，n-3次  
20 30 40 50 60  

第4回合在1個數中找最小值，找1次，n-4次  
總共找了4回合，n-1回合  
 
(n-1) + (n-2) + .... + 1 = n(n-1) / 2  
平均時間複雜度為: O(n²)  


實作:  
![selection_sort](https://github.com/OohelloworldoO/Note/blob/main/pictures/selection_sort.png)


<br/></br>  

### Binary Search  
在執行前有個必需條件，資料列需要是已經排序好的狀態  
原理是再已排序好的資料列中找出中間值，再將搜尋的目標值與中間值做比較  
如果目標值小於中間值，則往左邊資料列尋找  

e.g:    
10 15 25 40 45 55 60 80 90  
搜尋60  

實作:  
![Binary_Search](https://github.com/OohelloworldoO/Note/blob/main/pictures/Binary_Search.png)  

<br/></br>  

### Recursive Function  
遞迴(Recursive)的概念是將一個大的問題，分割成許多小問題去解決  
從程式設計角度來看，函式不單只能被其他函式呼叫，也能被自己呼叫，稱為遞迴(Recursive Function)  

遞迴函式通常需要有兩項條件  
 * 重複執行他自己  
 * 跳出執行的出口，避免造成無窮迴圈  

能夠使用遞迴函式，是因為函式堆疊(Stack)的特性  
當函是呼叫另一個函式時，需等候裡面的函示執行完
便是Stack資料結構**後進先出(LIFO)**  
<br/></br>  

#### 優點
 * 精簡  
 * 無需過多的local變數及暫存變數  



e.g:  
要做一個5!  
5 x 4 x 3 x 2 x 1  

實作:  
![recursive_funciton](https://github.com/OohelloworldoO/Note/blob/main/pictures/recursive_function.png)  


### Fibonacci Sequence  
0,1,1,2,3,5,8,13,21,34,55,89,....  
第0項值是0，第1項值是1，其他值會等於本身前兩項的值相加，因此公式可以定義為:  
F(0) = 0  
F(1) = 1  
F(n ) = F( n-1 ) + F( n-2 )  

<br/></br>  

實作:  
![fibonacci_seqeuence](https://github.com/OohelloworldoO/Note/blob/main/pictures/fibonacci_sequence.png)  








<br/></br>  
<br/></br>  
<br/></br>  
<br/></br>  
<br/></br>  
<br/></br>  
<br/></br>  

參考網站:  
https://ithelp.ithome.com.tw/users/20121027/ironman/4552  
https://ithelp.ithome.com.tw/users/20111557/ironman/2110  
參考書: 洪逸 資料結構、洪捷 演算法  