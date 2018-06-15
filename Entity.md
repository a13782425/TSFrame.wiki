# Entity(实体)

## 目录
* [构造函数](##构造函数)
* [公共方法](##公共方法)
* [ComponentValue(组件标识)](ComponentValue(组件标识))

## 构造函数
* API
    * Entity(Func,Func)//两个回调函数的构造方法

## 公共变量
* API
    * Int32 GetId()//获取唯一ID
    * [ComponentFlag](ComponentFlag) GetComponentFlag()//获取标记
    * Entity AddComponent(Int64)//添加组件
    * Entity RemoveComponent(Int64)//删除一个组件
    * Entity RemoveComponentAll()//删除所有组件
    * Entity SetValue(string, object)//设置值
    * Entity SetValue([ComponentValue](ComponentValue(组件标识)), object)//设置值
    * Entity SetValue(Int64, string, object)//设置值
    * T GetValue<T>(string)//取值
    * T GetValue<T>([ComponentValue](ComponentValue(组件标识)))//取值
    * T GetValue<T>(Int64, string)//取值
    * Entity CopyComponent(Entity)//将参数里的组件深拷贝到自己

### 示例
```Csharp
    void Start()
    {
        Entity entity1 = Observer.Instance
            .CreateEntity()
            .AddComponent(ComponentIds.Test)
            .SetValue(TestComponentVariable.value, "dasdas");//设置参数
        Debug.Log(entity1.GetValue<string>(TestComponentVariable.value));
    }
```

## ComponentValue(组件标识)
    需要点击"TSFrame/GenerateComponent"按钮,会生成ComponentNameVariable类,
    该类中会生成对应Component对应字段的ComponentValue
* API
    * Int64 ComponentId//组件ID
    * string TSPropertyName//属性名