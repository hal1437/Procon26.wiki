# Point
　　特性：通常構造体\<size_t,size_t\>  

```
struct Point;
```

　盤面における座標を管理するクラス。演算子のオーバーロードによってPoint型同士の演算と実数倍が可能になっている。  
上下左右に連続してアクセスしたい場合は[Utility](Utility)の[CLOCKWISE_FOR](CLOCKWISE_FOR)も参照するとよい。

### Member variable
| 変数名 |  型 | 説明 |
|-------|-----|-----|
|   x   | int | X成分|                                                                        
|   y   | int | Y成分|                                                                        

### Member functions
| 関数名             | 引数             | 戻り値                 | 説明                               |
|-----------------|------------------|------------------------|------------------------------------|
| (Constructor) | void             |       | デフォルトコンストラクタ             |
| (Constructor) | int,int          |       | x,yを初期化する                    |


### Operator
| 演算子名                | 引数                  | 戻り値   | 説明                                       |
|------------------------|----------------------|----------|-------------------------------------------|
| operator==             | [Point](Point)       | bool     | 自身と引数のPointが等しいかどうか比較する。     |
| operator!=             | [Point](Point)       | bool     | 自身と引数のPointが等しくないかどうか比較する。  |
| operator+              | [Point](Point)       | [Point](Point) | 自身と引数のPointの和を求める。         |
| operator-              | [Point](Point)       | [Point](Point) | 自身と引数のPointの差を求める。         |
| operator*              | float                | [Point](Point) | 自身を実数倍したPointを求める。         |
| operator/              | float                | [Point](Point) | 自身を実数倍したPointを求める。         |

### Non-member functions
| 関数名   | 引数                 | 戻り値       | 説明                     |
|------------|----------------------|--------------|--------------------------|
| operator<< | std::ostream,  [Point](Point) | std::ostream | ストリームへ出力する。   |
