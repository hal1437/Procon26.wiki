# Structure

今回の問題を解くに当たって、基本的なデータ構造を記す.
  
  
## Point 
整数型二次元ベクトル。主に位置、方向の表現に使用する。  
  
[演算子]：=,+,-,*T,/T,==,!=,std::ostream<<

## MultiBit
二次元配列クラス。ビット演算テンプレートクラス。  
テンプレート引数に大きさを指定することでサイズを指定して使用する。  
プロキシクラスによってoperator[]を実現しているため、operator[]をオーバーライドすることは推奨しない。
std::initialize_listで初期化できるが、内部ではbool型になる。
  
[基底クラス]  
[演算子]：=,&,|,^,<<,>>,&=,\=,^=,<<=,>>=,[size_t][size_t],std::ostream<<,std::istream>>  

## Matrix
盤面、ブロックを取り扱うクラス  
移動回転反転に加えて配置可能かテストすることも可能  
Get~関数によって参照ではなくコピーを取得できる。  
FieldとBlockはtypedefが存在する。  
  
[typedef] Matrix<Block_WIDTH,BLCOK_HEIGHT> Block,Matrix<FIELD_WIDTH,FIELD_HEIGHT> Field   
[演算子]：=,&,|,^,<<,>>,&=,\=,^=,<<=,>>=,[size_t][size_t],std::ostream<<,std::istream>>  

## Transform
石操作を保持するクラス。
位置、回転、反転を保持する
  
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
