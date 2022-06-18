# 什麼是Ruby?
```
Ruby是一中飯用的腳本程式語言
從資料分析、繪圖、3D建模、系統管理、遊戲開發等城市都可以使用Ruby開發
```

# 關於Rails
```
Rails是一款使用Ruby程式語言所開發出來的網站開發框架(Web Framework)
Ruby跟Rails的關係就像塑料原料跟塑料成品，沒有原料的話，就不會有成品
```
# Rails設計哲學  
在Rails世界有兩個主要的設計哲學
```
 * 慣例優於設定(Convention over Configuration CoC)
 * 不要做重複的事(Don't Repeat Yourself DRY)
```
 * 慣例優於設定
```
所謂的「慣例」就像是不成文的規定，當遇到某種情況的時候我們會用特定的方式來解決問題
或是該把某個功能的程式碼放在什麼地方，不過即使不照著慣例寫，也有別的方法可以達到一樣的目的。

在 Rails 裡有相當多這樣的慣例，例如像是專案的目錄結構、資料表的關連及命名等
順著 Rails 的慣例，程式碼可以變得更簡潔、優雅。甚至可以說在學習 Rails 的過程
除了學習 Ruby/Rails 的語法之外，也是在學習 Rails 的慣例。

```
 * 不要做重複的事
```
如果有些程式碼或結構一直重複的出現，就應該把重複的部份抽離出來
整理成為一個方法、類別或模組。這樣不僅可以重複使用
也會因此變得比較好維護，有發生問題也比較容易被發現。
```
#從C和C++到Ruby  
  
Ruby跟C/C++差異很大  
其中一個重要的理由是:Ruby跟C語言的 "不隱藏內部機制(No hidden mechanism)"  
原則完全阻於在兩個極端上  
Ruby讓人們工作更輕鬆，但執行其環境(runtime)負擔加重  
除非開始對Ruby程式碼做最佳化，否則不需要關心編譯器的臉色如何  
  
可以預期Ruby程式將比等價的C/C++程式慢得多  
也會驚訝於只需要了了幾行程式碼，就可以迅速完成  
  
Ruby是動態型別(Dynamically typed)  
Ruby的執行環境(runtime)會盡可能處理所有工作  
```
不需要事先知道Ruby程式將會被連結(link)到哪一個模組
或是哪一個方法(method)將會被呼叫
```
```
幸運的是，Ruby 與 C 有著良好的共生關係，Ruby 支援所謂的「擴充模組」  
這些由 C 語言寫成的模組能夠在 Ruby 程式中使用（而且看起來與一般 Ruby 模組無異）  
因此，你可以將你的 Ruby 程式中影響效能最大的部份劃分出去，用純粹的 C 語言來完成這些部分  
  
最後，Ruby 本身理所當然的是用 C 語言寫成。
```
# 與C語言的相似之處
與C++相同，在Ruby中…

 * 大多數的運算子都是一樣的（包含::），<<常常用來將元素串接在list之後。要注意的是：Ruby中你不需要使用->，永遠只需要 "."
 * public，private，與protected的功能在兩者是類似的
 * 物件的繼承一樣只需要一個字元，只是從 : 變成 <
 * 可以將你的程式碼放進模組(module)之中，類似 C++ 中的 namespace 的作法
 * 例外（Exceptions）的運作方式類似。雖然為了保護無辜的人們，我們把關鍵字改了
  
# 與C語言的不同之處  
  
 * 物件是強型別。（變數名稱則沒有任何的型別定義。）
 * 沒有巨集(macro)或是前處理器(preprocessor)、沒有轉型、沒有指標。
 * 沒有標頭檔(header files)、沒有typedef、沒有sizeof、也沒有enums。
 * 沒有#define。用常數來代替他們便可。
 * 在Ruby 1.8中，程式碼在執行期才被解譯，而不是被編譯成任何一種機械語言或是byte-code。
 * 所有的變數都存放在堆疊(heap)中。因此，你不需要自行釋放他們，垃圾回收機制(Garbage collector)會處理他們。
方法的參數是傳參考，而非傳值。
 * 用 require 'foo' 而不是 #include <foo> 或是 #include "foo"。
 * 你不能在程式碼中插入組合語言。
 * 每行的結尾不需要分號。
 * 在 if 和 while 這類條件運算式中，你可以省略括號。
 * 呼叫方法的括號通常是選擇性的。
 * 你不會常常使用大括號。一般只需要使用 end 關鍵字來結束一個多行的區塊（像是 while 迴圈。）
 * do關鍵字被稱作「block」，Ruby中沒有C語言的「do statement。」
 * 「block」這個詞在 Ruby 中有著不同的意義。它是指一段可以結合到一個方法呼叫的程式碼，使得該方法的本體在執行時可以呼叫該段程式碼。
 * 你不需要事先宣告變數，當你需要一個變數時直接使用一個新名字就可以了。
 * 當測試真值的時候，除了 false 與 nil 之外的東西都視為真（包含 0，0.0，以及"0"。）
 * Ruby沒有字元(char)型別，只有長度為一的字串。
 * 字串並不需要一個空位元組作為結束。
 * 陣列宣告使用中括號而非大括號。
 * 當你加入更多元素到陣列中時，陣列會自動變大。
 * 如果你將兩個陣列相加，你會得到一個更大的新的陣列，而不是指標運算的結果。
 * 大多數的情況下，一切都是一個運算式。（也就是說，while之類的東西實際上會被當做一個rvalue。）

# 迭代 (Iteration)
Ruby 有兩個常用的特色你可能沒見過  
 “程式區塊(blocks)” 和迭代子(iterators)”  
不像使用索引的迴圈(例如 C, C++ 和 pre-1.5 Java)，或是迴圈控制結構(例如 Perl 的 for (@a) {...}，或是 Python 的 for i in aList: ...)
```
some_list.each do |this_item|
  # 我們在程式區塊中
  # 處理 this_item
end
```

# 一切東西都有值

表達式(expression)和敘述(statement)沒有差別，都會有回傳值
即使那個值是 nil(Ruby中的nil和python中的None類似)
```
x = 10
y = 11
z = if x < y
      true
    else
      false
    end
z # => true
```
# Symbols 不是輕量化的字串
Symbols 就如同一個識別符號  
一個 symbol 就代表它是”誰”了，而不是代表它是”什麼”  
```
irb(main):001:0> :george.object_id == :george.object_id
=> true
irb(main):002:0> "george".object_id == "george".object_id
=> false
irb(main):003:0>
```

# 所有東西都是物件

這件事情，讓我想到Linux的"萬物皆檔案"

# 其餘的等我實際玩過之後再補上



資料來源網址:  
 * https://railsbook.tw/chapters/01-ecosystem-and-introduction
 * https://www.ruby-lang.org/zh_tw/documentation/ruby-from-other-languages/