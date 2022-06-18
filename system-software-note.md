
# 筆記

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
C 語言的動態記憶體配置可以讓程式在需要使用到大量的記憶體時，動態的取得更多的記憶體空間
  在使用完之後也可以將不再需要使用的記憶體釋出，也就是說它可以讓程式設計者自行管理記憶體的使用
C 語言動態記憶體配置的相關函數位於 stdlib.h 這個 C 語言的標準函式庫中，以下是主要的幾個函數：

* malloc 函數
代表 memory allocation，用來配置指定大小的記憶體空間，傳回新空間第一個位元組的記憶體位址，配置的空間處於尚未初始化的狀態
* calloc 函數
calloc 代表 contiguous allocation，用來配置陣列用的記憶體空間，傳回新空間第一個位元組的記憶體位址，配置的空間會被初始化為 0
* free 函數
釋放之前使用 malloc 或 calloc 函數所配置的記憶體空間
* realloc 函數
改變已配置記憶體空間的大小
```

# 結構化的語意
```
* 指定 a=5
* 運算 b+3*d
* 循序 s1;s2;s3...
* 分支 if(...)...else(...)
* 迴圈 for (...)(...),while (...)(...)
* 函數 a()(...), a();
```
編譯器的六大階段:
* 1.詞彙掃描(Lexer)
將整個程式分成一個個的基本詞彙(token)

* 2.語意剖析(Parser)
剖析器利用語法規則進行比對，以逐步建立語法樹

* 3.語意分析(Semantic Analysis)
為語法樹加註節點型態，並檢查型態是否相容，然後輸出語意樹

* 4.中間碼產生(P-code Generator)
語意樹被轉換成中間碼

* 5.最佳化(Optimization)
考慮站存器的配置問題，降低指令數量，增加效率

* 6.組合語言產生(ASM generator)
將中間碼轉換為組合語言輸出


----  
# compile程式碼理解
```  
strstr() 用來搜尋字串，要使用strtok的話需要引入標頭檔<string.h>  
```  
 * strstr函式原型為char*strstr(char *str1,const char *str2);  
```  
strstr()會將str1字串搜尋str2字串，有找到會回傳指向str1的指標並且指向第一次符合的位置  
沒找到的話會回傳null  
```
```
sprintf()將格式化的數據寫入字符串  
  
組成一個具有相同文本的字符串，如果格式用於printg  
而不是將其打印，而是將內容儲存為C字串在所指向的緩衝區str  
```  
 * int sprintf(char *str,const char *format,...);  
  
compiler程式碼中的 * sprintf(eset, " %s ", set);    
會把set(裡面是加減乘除)印到eset字串裡面變成(空格)set(空格)  
假如eset裡面已經有東西了，那便會被蓋掉    
  
```  
compiler程式碼:  
一個程式(PROG)是一堆陳述(STMTS)  
一個區塊(BLOCK)是一堆陳述+{}  
一個STMTS=STMTS*(0次以上)  
STMT=WHILE | BLOCK | ASSIGN(指定陳述)  
WHILE = while (E) STMT   
 STMT可能再展開變成一個BLOCK  
ASSIGN = id '=' E;  
E(運算式) = F (op E)*  
F = (E) | Number | Id  
```
---
以下相關函數位於#include<stdlib.h>c語言的標準函式庫中  

```
void *malloc(size_t size);
void *calloc(size_t nmemb, size_t size);
void free(void *ptr);
void *realloc(void *ptr, size_t size);
```
  
 * malloc 代表memory allocation，用來配置指定大小的記憶體空間，傳回新空間第一個位元組的記憶體位置  
配置的空間處於尚未初始化的狀態  
  
 * calloc 代表 contiguous allocation，用來配置陣列用的記憶體空間，傳回新空間第一個位元組的記憶體位址，配置的空間會被初始化為 0。  
  
 * free 函數 釋放之前使用 malloc 或 calloc 函數所配置的記憶體空間。
  
 * realloc 函數 改變已配置記憶體空間的大小  

查詢資料網址:   https://blog.gtwang.org/programming/c-memory-functions-malloc-free/

  
# define
#define叫做宏定義命令，就是一個標示符號來表示一個字符串  
如果在後面的代碼中出現了該標示符，就會替換成指定的字符串  

例如:  
```
#include
#define N 100
int main(){
int sum = 20 +N;
printf("%d\n", sum);
return 0;
}
```
結果:
```
120
```
---
  
# c6程式碼理解
gcc -w(忽略所有警告) -W(要警告) -W all(全部警告都要) -s(編譯的過程都會印出)
```
#include<stdio.h>
int main(){
printf("hello, world"\n);

ENT    (如果是0，便不會保留任何區域變數暫存器)
ADDR   (字串位置)
PSH    (PUSH的縮寫，把hello world推到堆疊裡面(a))
PRTF   (printf)
ADJ  1    (要把堆疊調整一格回去)
return 0;
IMM 0   (立即值)a=0
LEV   (leave)
}
LEV  (leave)
```
以下是堆疊機指令:
```
指令   意義                                                    實作

LEA : load local address 載入區域變數位址                       a = (int)(bp + *pc++); 
IMM : load immediate 載入立即值                                a = *pc++;
ADDR: load global address 載入位址 （通常是字串常數）             a = *pc++;
JMP : jump               跳躍指令                              pc = (int *)*pc;
JSR : jump to subroutine 跳到副程式(前面會顯示是第幾個指令)      *--sp = (int)(pc + 1); pc = (int *)*pc;
BZ  : branch if zero     if (a==0) goto m[pc]                 pc = a ? pc + 1 : (int *)*pc;
BNZ : branch if not zero if (a!=0) goto m[pc]                 pc = a ? (int *)*pc : pc + 1;
ENT : enter subroutine   進入副程式                            *--sp = (int)bp; bp = sp; sp = sp - *pc++;
ADJ : stack adjust       調整堆疊                              sp = sp + *pc++;
LEV : leave subroutine   離開副程式                            sp = bp; bp = (int *)*sp++; pc = (int *)*sp++;
LI  : load int           載入整數                              a = *(int *)a;
LC  : load char          載入字元                              a = *(char *)a;
SI  : store int          儲存整數                              *(int *)*sp++ = a;
SC  : store char         儲存字元                              a = *(char *)*sp++ = a;
PSH : push               推入堆疊                              *--sp = a;
OR  : a = a OR pop       pop 代表從堆疊中取出一個元素           a = *sp++ |  a;
XOR : a = a XOR pop                                           a = *sp++ ^  a;
AND : a = a AND pop                                           a = *sp++ &  a;
EQ : a = a EQ pop                                             a = *sp++ == a;
NE : a = a NE pop                                             a = *sp++ != a;
LT : a = a LT pop                                             a = *sp++ <  a;
GT : a = a GT pop                                             a = *sp++ >  a;
LE : a = a LE pop                                             a = *sp++ <= a;
GE : a = a GE pop                                             a = *sp++ >= a;
SHL : a = a SHL pop                                           a = *sp++ << a;
SHR : a = a SHR pop                                           a = *sp++ >> a;
ADD : a = a ADD pop                                           a = *sp++ +  a;
SUB : a = a SUB pop                                           a = *sp++ -  a;
MUL : a = a MUL pop                                           a = *sp++ *  a;
DIV : a = a DIV pop                                           a = *sp++ /  a;
MOD : a = a MOD pop                                           a = *sp++ %  a;
EXIT : 終止離開                                                return *sp;
```
LEA 位置0放的是函數呼叫地返回點，1儲存了bp，所以從2開始載入區域變數位置  
--argc =argc位置-1 ; ++argv =argv位置+1 //略過1個位置  
  
---
# argc、argv[]
如果今天寫c不帶任何參數，那看起來便會像這樣
```
#include<stdio.h>
int main(){
return 0;
}
```
如果你寫的c要帶參數的話，會像這樣
```
#include<stdio.h>
int main(int argc, char *argv[]){
return 0;
}
```
 * argc是argument count，也就是所帶參數的數目
 * argv[]是一個陣列，他會分析所帶的參數放到陣列內
```
比如說以ping 127.0.0.1
argc會是2
argv[0]是ping，argv[1]是127.0.0.1
```
  
# gcc參數
  
各種字尾和檔案間的關係
```
FILE.c | 需作前置處理 (preprocess) 的 C 語言原始程式
FILE.i | 不需作前置處理的 C 語言原始程式
FILE.m | Objective-C 的原始程式，且必需和程式庫 'libobjc.a' 連結才能執行
FILE.h | C 語言標頭檔 (header file)
FILE.ccFILE.cxxFILE.C | 需作前置處理的 C++ 語言原始程式
FILE.ii | 不需作前置處理的 C++ 語言原始程式
FILE.s | 組合語言檔
FILE.S | 需作前置處理的組合語言檔
```
# 整體參數：
```
-x LANGUAGE
GCC 會以檔案字尾來判定是何種語言來作編譯，而本參數的作用為指定後續的檔案之語言種類，不管其字尾為何，LANGUAGE 的可能內容為
c
objective-c
c++
c-header
cpp-output
c++-cpp-output
assembler
assembler-with-cpp
這些指定的語言會一直作用到下一個 -x 參數

-x none
不指定任何語言，以輸入檔案的字尾為準
當只希望作某階段的編譯時，用 -x 可指定編譯的起點，下述的參數可以指定編譯終點

-E
此參數指定只作完 perprocess 便停止，不作接下來 compiler 等動作，並輸出到標準輸出 (stdout) 去，對於不需前置處理的檔案本參數無效

-S
只進行到 compiler 便停止，因此輸出為一組合語言檔，在內定的輸出檔名為輸入檔名去除 .c 或 .i 等字尾之後加上 .s 而成

-c
只 compile 或 assemble 輸入檔案，而不作連結，因此輸出為一目的檔 (object file)， 內定的檔名為去除 .c、.i 或是 .s 等之後加上 .o 而成

-o FILE
不管在那一階段結束動作，都可用此參數將內定的輸出檔名改成 "FILE"；若是沒用此參數，最後產生的可執行檔檔名內定為 "a.out"
在各階段結束的輸出內定檔名請看上列參數

-v
將正在執行的編譯階段及編連程式的版本輸出至標準錯誤輸出 (standard error output)
-pipe
在不同階段之編譯時，使用管線 (pipe) 取代暫存檔，在某些系統上的組譯程式 (assembler) 由於不能由管線讀取資料，而使得這參數無效
但對 GNU assembler 而言此參數當然可用
```
其餘需要時，此網站有更詳細的解說: https://magicjackting.pixnet.net/blog/post/72822288

# 費波那契數
```
用文字來說，就是費氏數列由0和1開始，之後的費波那契數就是由之前的兩數相加而得出。首幾個費波那契數是：
1、1、2、3、5、8、13、21...
特別指出，0不是第一項，而是第零項。
```

#JIT
```
Just-In-Time(JIT)編譯器是java的一個組件，用於提高運行時的Java應用程序效能
在選中某個方法進行編譯時，JVM會將其字節碼提供給JIT編譯器，JIT編譯器必須了解字節碼
的語意和語法，才能進行正確編譯方法
```
```
編譯包括以下階段:
 * 內聯
 * 局部優化
 * 控制流優化
 * 全局優化
 * 本機代碼產生
```
除了本機代碼生成之外，所有階段都是跨平台代碼  
```
-內聯
將較小的方法數併入，或內聯到期調用者樹的過程
可加快對經常執行的方法調度

-局部優化
局部優化一次分析並改進一小部分代碼
多個局部優化實現並測試在一流的靜態編譯中使用的技術

-控制流優化
控制流優化分析方法內部的控制流(或著特定部分)
並重新安排代碼路徑以提高效率

-全局優化
全局優化立即對整個方法生效
他們的成本更高，需要更多編譯時間
但可顯著提高性能

-本機代碼生成
本機代碼生成過程根據平台體系結構的不同而有所不同
通常在此編譯階段中，方法數將轉換為機器碼指令
並根據體系結構特徵執行一些較小的優化
```
詳細資料可參考: https://ithelp.ithome.com.tw/articles/10234011

# 關於Ruby
 * https://github.com/OohelloworldoO/Note/wiki/Ruby