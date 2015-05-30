# Structure

今回の問題を解くに当たって、基本的なデータ構造を記す.
  
  
## Point 
整数型二次元ベクトル。主に位置、方向の表現に使用する。  
  
[演算子]：=,+,-,*T,/T,==,!=,std::ostream<<

## MultiBit
二次元配列クラス。ビット演算テンプレートクラス。  
テンプレート引数に大きさを指定することでサイズを指定して使用する。  
ビット演算を用いるため、大きさは8の倍数にしかとれない。  
また、プロキシクラスによってoperator[]を実現しているため、operator[]をオーバーライドすることは推奨しない。
std::initialize_listで初期化できるが、内部ではbool型になる。
  
[基底クラス]  
[演算子]：=,[],std::ostream<<,std::istream>>  

## Block
8,8でブロックを扱うクラス。
GetRotateにより回転後のブロック、GetReverseにより反転後のブロックを抽出できる。
  
[派生クラス]：MultiBit\<BLOCK_HEIGHT,BLOCK_WIDTH\>  
[演算子]：=,[],std::ostream<<,std::istream>>  


## Field
32,32で盤面を扱うクラス。
Projectionにより石操作を確定し、
isLayPossibleによって石操作が可能であるか判別する。
GetListLayPossibleによって石が置けることのできるリストを取得する。
  
[派生クラス]：MultiBit\<FIELD_HEIGHT,FIELD_WIDTH\>  
[演算子]：=,[],std::ostream<<,std::istream>>  

## Hand
石操作を保持するクラス。
石、位置、回転、点反転を保持する

[演算子]：=,std::ostream<<

## Problem
問題を管理するクラス、テキストファイルをBlockとFieldに変換する。  
GetBlockで石の取得、GetFieldで盤面の取得、
Countで石の数を取得する。

[演算子]：=

## Answer
回答を管理するクラス。
SetFieldで初期盤面を登録した後、AddBlockで石操作を追加し、Exportで出力する。

[演算子]：=
