# 系統程式筆記
```
E(運算式expression) T(turn) 
機率函式庫：rlib.c
	int randInt(int n):隨機傳回一個小於 n 的整數 (0,1,2…, n-1)
	用法:randInt(5) 會傳回 0, 1, 2, 3, 4 其中之一
	int randChar(char *set):隨機傳回 set 中的一個字元
	用法:randChar("0123456789") 會傳回一個隨機的數字

argc 下的多少參數
argv 存放參數字串

token=str 
token是接下來要取的詞彙(字母)

中括號[]
代表一群字的集合

大括號()
單純用來括住一個範圍，並用星號、加號、問號代表重複次數
*(重複0次以上，用while) ?(重複0或1次，用if) +(重複一次以上)
```

# 結構化的語意
```
* 指定 a=5