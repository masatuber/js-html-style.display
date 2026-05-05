# 要素の非表示

# style.displayプロパティとは

Styleオブジェクトのdisplayプロパティのこと

visibilityを使用したボタンをクリックすると、画像があった部分は空白になるだけで、その空間は残ります。

参考の記事⇓

[【JavaScript入門】すぐわかる！ style.displayプロパティを使ってみよう](https://www.sejuku.net/blog/77705)

# (text.style.display === "none") ? "block" : "none";の記述について

 なぜifなしで評価可能かを調べる
```text
JavaScriptでは
if は「文（statement）」
三項演算子は「式（expression）」
という違いがあります。
式は「値を返す」ので、そのまま代入や引数に使えます。
// 三項演算子は値を返す
let result = (条件) ? 値1 : 値2;

一方 if は値を返さないため、直接代入には使えません。
```
