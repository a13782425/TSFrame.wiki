# ComponentFlag(组件标签)

## 目录
* [静态变量](##静态变量)
* [公共变量](##公共变量)
* [公共方法](##公共方法)

## 静态变量

* API
    * ComponentFlag None//返回一个为0的标签


## 公共变量

* API
    * Int64 PlayerLowFlag//用户低位标记
    * Int64 PlayerHighFlag//用户高位标记
    * Int64 SystemLowFlag//框架低位标记
    * Int64 SystemHighFlag//框架高位标记

## 公共方法

* API
    * bool HasFlag(ComponentFlag)//是否包含另一个标签
    * bool HasFlag(Int64)//是否包含另一个组件Id
    * ComponentFlag SetFlag(Int64)//设置一个组件Id
    * ComponentFlag RemoveFlag(Int64)//删除一个组件Id
