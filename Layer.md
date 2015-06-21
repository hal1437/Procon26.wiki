# Layer
　　特性：テンプレートクラス\<size_t,size_t\>  
親クラス：public std::vector  

```
template<size_t MATRIX_WIDTH,size_t MATRIX_HEIGHT>
class Layer;
```

　MatrixとTransformを可変長配列で保持できるようにしただけのもの。std::vectorを継承していいのか不安。  
メンバ関数、演算子、非メンバ関数は親クラス継承のもののみ。 正直std::vector\<std::pair\<Block,Transform\>\>のアクセス方法が変わったみたいなもの 
　