# Matrix
　　特性：テンプレートクラス\<size_t,size_t\>  
親クラス：[MultiBit](MultiBit)  

```
template<size_t MATRIX_WIDTH,size_t MATRIX_HEIGHT>
class Matrix;
```

　テンプレート引数に与えた大きさで二次元配列を保持するクラス。[MultiBit](MultiBit)を継承し、一つの要素につき1bitになるように最適化した。メンバ関数によって競技ルールにおける石操作を適用できる。  
　要するにbool型の二次元配列をテンプレート引数で大きさ変更できるようにしてビット単位で最適化して、競技ルールに従って関数追加しただけのもの。

## Method
| 関数名             | 引数             | 戻り値                 | 説明                                                   | 備考                                                                   |
|--------------------|------------------|------------------------|--------------------------------------------------------|------------------------------------------------------------------------|
| Projection         | Matrix           | current&               | 自身に引数のMatrixを重ね合わせる                       |                                                                        |
| Projection         | Matrix,Transform | current&               | 自身に引数のMatrixを変形させ重ね合わせる               |                                                                        |
| ReverseProjection  | Matrix           | current&               | Matrixが1の部分のみ自身の値を反転させる。              | ProjectionがOR演算に対してこちらはXOR演算。                            |
| ReverseProjection  | Matrix           | current&               | 変形させたMatrixが1の部分のみ自身の値を反転させる。    |                                                                        |
| Cross              | Matrix           | bool                   | 引数のMatrixと衝突する位置があればtrueを返す           |                                                                        |
| Cross              | Matrix,Point     | bool                   | 引数のMatrixを並行移動し衝突する位置があればtrueを返す |                                                                        |
| Cross              | Matrix,Transform | bool                   | 引数のMatrixを変形し衝突する位置があればtrueを返す     |                                                                        |
| ProjectionTest     | Matrix,Transform | bool                   | Projectionできるかテストし可能であればtrueを返す。     |                                                                        |
| GetListLayPossible | Matrix           | std::vector<Transform> | Projectionが可能になる変形を全て求める。               |                                                                        |
| Transform          | Transform        | current&               | 自身をTransformに従って変形する。                      |                                                                        |
| Move               | Point            | current&               | 自身を並行移動する。                                   |                                                                        |
| Move               | Constants::ANGLE | current&               | 自身を回転移動する。                                   |                                                                        |
| Reverse            | bool = ture      | current&               | 自身を反転移動する。                                   |                                                                        |
| Get~~~             | *                | *                      | 自身を変更せずに変更させたコピーを生成して返す         | Projection, ReverseProjection, Transform, Move, Rotate, Reverse が対象 |
| Normalize          | void             | current&               | 変形を無効化し一意のMatrixに変形する                   |                                                                        |
| toBitset           | void             | std::bitset            | なんだかんだしてbitsetに変換する                       |                                                                        |