# Component(组件)

    组件中不允许有方法,只允许有字段或者属性

## 目录
* [IComponent(基类)](##IComponent(基类))
* [IReactiveComponent(数据驱动组件)](##IReactiveComponent(数据驱动组件))
* [DataDriven(数据驱动)](DataDriven(数据驱动))
* [DontCopy(不拷贝)](DontCopy(不拷贝))

## IComponent(基类)
    所有组件都要继承这个
* API
    * Int64 CurrentId //该组件编号
### 示例
```Csharp
    public class TestComponent : IComponent
    {
        public Int64 CurrentId { get { return ComponentIds.TEST; } }

        public string value;
    }
```

## IReactiveComponent(数据驱动组件)
    修改数据通知系统的组件,需要给数据驱动字段或者属性添加DataDriven特性

### 示例
```Csharp
    public class TestComponent : IComponent,IReactiveComponent
    {
        public Int64 CurrentId { get { return ComponentIds.TEST; } }
        [DataDriven]
        public string value;
    }
```

## DataDriven(数据驱动)
    作为需要数据驱动的字段或者属性的标识符

### 示例
```Csharp
    public class TestComponent : IComponent,IReactiveComponent
    {
        public Int64 CurrentId { get { return ComponentIds.TEST; } }
        [DataDriven]
        public string value;
    }
```

## DontCopy(不拷贝)
    此表示符为在需要深拷贝Component的时候不拷贝对应字段或属性的值

### 示例
```Csharp
    public class TestComponent : IComponent
    {
        public Int64 CurrentId { get { return ComponentIds.TEST; } }
        [DontCopy]
        public string value;
    }
```