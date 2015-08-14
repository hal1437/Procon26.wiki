# Matrix
　　特性：テンプレートクラス\<size_t,size_t\>  
親クラス：[MultiBit](MultiBit)  

```
template<size_t MATRIX_WIDTH,size_t MATRIX_HEIGHT>
class Matrix;
```

　テンプレート引数に与えた大きさで二次元配列を保持するクラス。[MultiBit](MultiBit)を継承し、一つの要素につき1bitになるように最適化した。メンバ関数によって競技ルールにおける石操作を適用できる。  
　要するにbool型の二次元配列をテンプレート引数で大きさ変更できるようにしてビット単位で最適化して、競技ルールに従って関数追加しただけのもの。

### Member functions
| 関数名             | 引数             | 戻り値                 | 説明                               |
|-----------------|------------------|------------------------|--------------------------------------------------------|
| (Constructor) | void             |       | デフォルトコンストラクタ          |                                                                        
| (Constructor) | [Base](MultiBit) |       | MultiBitの内容をコピーする          |                                                                        
| (Constructor) | std::initializer_list<  std::initializer_list\<T\>> |       | Tをboolに変換しコピーする          |                                                                        
| Projection         | [Matrix](Matrix)           | [Matrix](current)&               | 自身に引数のMatrixを重ね合わせる                       |                                                                        
| Projection         | [Matrix](Matrix),  [Trasform](Transform) | [Matrix](current)&               | 自身に引数のMatrixを変形させ重ね合わせる               |                                                                        
| ReverseProjection  | [Matrix](Matrix)           | [Matrix](current)&               | Matrixが1の部分のみ自身の値を反転させる。              | 
| ReverseProjection  | [Matrix](Matrix)           | [Matrix](current)&               | 変形させたMatrixが1の部分のみ自身の値を反転させる。    |                                                                        
| Cross              | [Matrix](Matrix)           | bool                   | 引数のMatrixと衝突する位置があればtrueを返す           |                                                                        
| Cross              | [Matrix](Matrix),  [Point](Point)     | bool                   | 引数のMatrixを並行移動し衝突する位置があればtrueを返す |                                                                        
| Cross              | [Matrix](Matrix),  [Transform](Transform) | bool                   | 引数のMatrixを変形し衝突する位置があればtrueを返す     |                                                                        
| ProjectionTest     | [Matrix](Matrix),  [Transform](Transform) | bool                   | Projectionできるかテストし可能であればtrueを返す。     |                                                                        
| GetListLayPossible | [Matrix](Matrix)           | std::vector  <[Trasform](Transform)> | Projectionが可能になる変形を全て求める。               |                                                                        
|Transform           | [Trasform](Transform)        | [Matrix](current)&               | 自身をTransformに従って変形する。                      |                                                                        
| Move               | [Point](Point)            | [Matrix](current)&               | 自身を並行移動する。                                   |                                                                        
| Rotate               | [ANGLE](Constants) | [Matrix](current)&               | 自身を回転移動する。                                   |                                                                        
| Reverse            | bool = ture      | [Matrix](current)&               | 自身を反転移動する。                                   |                                                                        
| Get~~~             | *                | *                      | 自身を変更せずに変更させたコピーを生成して返す         | 
| Normalize          | void             | [Matrix](current)&               | 変形を無効化し一意の[Matrix](Matrix)に変形する                   |                                                                        
| toBitset           | void             | std::bitset            | なんだかんだしてbitsetに変換する                       |                                                                        

### Operator
| 演算子名                                    | 引数          | 戻り値   | 説明                                                   |
|---------------------------------------------|---------------|----------|--------------------------------------------------------|
| operator[]                                  | size_t,size_t | bool     | プロキシクラスによって二次元配列の位置にアクセスする。 |
| operator==                                  | [Matrix](current)       | bool     | 自身と引数のMatrixが等しいかどうか比較する。           |
| operator!=                                  | [Matrix](current)       | bool     | 自身と引数のMatrixが等しくないかどうか比較する。       |
| operator<                                   | [Matrix](current)       | bool     | 自身と引数の大小を比較する。                           |
| operator~                                   | [Matrix](current)       | [Matrix](current)& | ビットを反転する。                                     |
| operator&  operator\|  operator^               | [Matrix](current)       | [Matrix](current)  | AND演算を行う。                                        |
| operator~=  operator&=  operator|=  operator^= | current       | [Matrix](current)& | ビット演算し代入する。                                 |
| operator>>  operator<<                       | size_t        | [Matrix](current)  | ビットシフトを行う。                                   |
| operator>>=  operator<<=                     | size_t        | [Matrix](current)  | ビットシフトを行い代入する。                           |

### Non-member functions
| 関数名   | 引数                 | 戻り値       | 説明                     |
|------------|----------------------|--------------|--------------------------|
| operator<< | std::ostream,  [Matrix](Matrix) | std::ostream | ストリームへ出力する。   |
| operator>> | std::istream,  [Matrix](Matrix) | std::istream | ストリームから入力する。 |

### Constants
| 識別子        | 定数 |
|--------------|-----|
| FIELD_HEIGHT | 32  |
| FIELD_WIDTH  | 32  |
| BLOCK_HEIGHT | 8   |
| BLOCK_HEIGHT | 8   |

### Aliases
| 型名                              | 別名  |
|----------------------------------|-------|
| Matrix\<BLOCK_WIDTH,BLOCK_HEIGHT\> | Block |
| Matrix\<FIELD_WIDTH,FIELD_HEIGHT\> | Field |


