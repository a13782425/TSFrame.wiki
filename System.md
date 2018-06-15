# System(系统)

## 目录
* [ISystem(基类))](##ISystem(基类))
* [IInitSystem(初始化系统)](##IInitSystem(初始化系统))
* [IExecuteSystem(循环系统)](##IExecuteSystem(循环系统))
* [IReactiveSystem(触发系统)](##IReactiveSystem(触发系统))
* [混合系统](##混合系统)

## ISystem(基类)
    所有系统基类,实现系统不从此类继承

## IInitSystem(初始化系统)
    初始化系统基类,初始化执行一次
* API
    * void Init(void) //初始化调用次数
### 示例
```Csharp
    public class TestInitSystem : IInitSystem
    {
        public void Init()
        {
            Debug.Log("我是一个初始化系统");
        }
    }
```

## IExecuteSystem(循环系统)
    循环系统基类,每帧执行一次
* API
    * [ComponentFlag](ComponentFlag) ExecuteCondition//执行条件
    * void Execute(void)//循环执行函数
### 示例
```Csharp
    public class TestExecuteSystem : IExecuteSystem
    {
        public ComponentFlag ExecuteCondition 
        { 
            get {
                return Observer.Instance.GetFlag(ComponentIds.Test1,ComponentIds.Test2);
                } 
        }
        public void Execute()
        {
            Debug.Log("我是一个循环系统");
        }
    }
```

## IReactiveSystem(循环系统)
    触发系统基类,特殊条件触发
* API
    * [ComponentFlag](ComponentFlag) ReactiveCondition//执行条件
    * [ComponentFlag](ComponentFlag) ReactiveIgnoreCondition//执行忽略条件
    * void Execute(List<Entity>)//触发执行函数

### 示例
```Csharp
    public class TestReactiveSystem : IReactiveSystem
    {
        public ComponentFlag ReactiveCondition 
        { 
            get {
                return Observer.Instance.GetFlag(ComponentIds.Test1,ComponentIds.Test2);
                } 
        }
        public ComponentFlag ReactiveIgnoreCondition 
        { 
            get {
                return Observer.Instance.GetFlag(ComponentIds.Test3);
                } 
        }
        public void Execute(List<Entity>)
        {
            Debug.Log("我是一个触发系统");
        }
    }
```

## 混合系统
    多个系统类型组合
### 示例
```Csharp
    public class TestInitSystem : IInitSystem,IExecuteSystem
    {    
        public ComponentFlag ExecuteCondition 
        { 
            get {
                return Observer.Instance.GetFlag(ComponentIds.Test1,ComponentIds.Test2);
                } 
        }
        public void Execute()
        {
            Debug.Log("我是一个循环系统");
        }
        public void Init()
        {
            Debug.Log("我是一个初始化系统");
        }
    }
```