# Heuristic
　　特性：抽象テンプレートクラス\<class ReturnType,class ArgType\>  

```
template<class ReturnType,class ArgType>
class Heuristics;
```

　あらゆるものを評価する規定クラス。引数をArgTypeが引数でReturnTypeで戻り値となる。  

### Member functions　

| 関数名     | 引数     | 戻り値                 | 説明                               |
|-----------|---------|------------------------|--------------------------------------|
| virtual Execution = 0 | ArgType | ReturnType | ArgsTypeを評価する。          |                                                                        
