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

 * 大多數的運算子都是一樣的（包含::），<<常常用來將元素串接在list之後。要注意的是：Ruby中你不需要使用->，永遠只需要 '.'
 * public，private，與protected的功能在兩者是類似的
 * 物件的繼承一樣只需要一個字元，只是從 : 變成 <
 * 可以將你的程式碼放進模組(module)之中，類似 C++ 中的 namespace 的作法
 * 例外（Exceptions）的運作方式類似。雖然為了保護無辜的人們，我們把關鍵字改了



資料來源網址:  
 * https://railsbook.tw/chapters/01-ecosystem-and-introduction
 * https://www.ruby-lang.org/zh_tw/documentation/ruby-from-other-languages/