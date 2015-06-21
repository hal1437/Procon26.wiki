# Answer
　　特性：通常クラス  
親クラス：protected [Layer](Layer)  

```
class Answer;
```

　問題の回答を保持するクラス。一つの[Field](Matrix)と可変長個の[Block](Matrix)と[Transform](Transform)を内包している。protected継承なのでLayerにキャストは推奨しない。

### Member functions
| 関数名             | 引数               | 戻り値      | 説明                                             |
|-------------------|-------------------|------------|--------------------------------------------------|
| (Constructor)     | void              |            | デフォルトコンストラクタ                     |
| (Constructor)     | [Problem](Problem)|            | SetProblem関数を呼び出す                   |
| SetProblem        | [Problem](Problem)| void       | 問題をインポートし可変長配列の大きさを決定する。 |
| SetField          | [Field](Matrix)   | void       | 初期盤面を再設定する。                       |
| SetBlock          | size_t, [Block](Matrix) | void | indexの番号のブロックを再設定する。           |
| SetTransform      | size_t, [Transform](Transform) | void| indexの番号の変形を設定する。          |
| GetField          | void              | [Field](Matrix)& | 初期盤面を取得する。                  |
| GetBlock          | size_t            | [Block](matrix)&     | indexの番号のブロックを取得する。   |
| GetTransform      | size_t            | [Transform](Transform)& | indexの番号の変形を取得する。    |
| GetProjectedField | void              | [Field](Matrix)      | 初期盤面にブロックを全て投影した盤面を取得する。|
| Export            | std::string       |  bool      |    回答を引数のパスに出力する。                       |
 
### Non-member functions
| 関数名          | 引数           | 戻り値    | 説明                 |
|----------------|---------------|----------|----------------------|
| operator<<     | size_t,size_t | bool     | ostreamにExportする。 |
