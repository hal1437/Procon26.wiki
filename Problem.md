# Problem
　　特性：通常クラス  
親クラス：protected [Layer](Layer)  

```
class Problem;
```

　問題を保持するクラス。一つの[Field](Matrix)と可変長個の[Block](Matrix)と[Transform](Transform)を内包している。protected継承なのでLayerにキャストは推奨しない。

### Member functions
| 関数名           	| 引数        	| 戻り値      	| 説明                              	|
|---------------	|-------------	|-------------	|-----------------------------------	|
| (Constructor) 	| void        	|             	| デフォルトコンストラクタ                 	|
| (Constructor) 	| std::string 	|             	| 問題をInportする。                	|
| ToString      	| void        	| std::string 	| std::stringに変換する。           	|
| Export        	| std::string 	| bool        	| 問題を出力する。                  	|
| Inport        	| std::string 	| bool        	| 問題を入力する。                  	|
| GetField      	| void        	|[Field](Matrix)| 初期盤面を取得する。              	|
| GetBlock      	| size_t      	|[Block](Matrix)| indexの番号のブロックを取得する。   	|
| Count         	| void        	| size_t      	| 問題のブロックの数を取得する。      	|

### Non-member functions
| 関数名     | 引数        	                | 戻り値      | 説明                    |
|-----------|-----------------------------------|------------|------------------------|
| operator<<| std::ostream,  [Problem](Problem) |std::ostream| ostreamにExportする。   |

