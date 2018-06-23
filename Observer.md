# Observer(观察者)
把控全局，负责管理和协调Entity,Component,System。全局唯一
## 目录
* [Single(单例))](##Single(单例) "单例")
* [Config(配置)](##Config(配置) "框架全局配置")
* [GameLaunch(启动)](##GameLaunch(启动) "启动框架")
* [System(系统)](##System(系统) "游戏系统")
* [Entity(实体)](##Entity(实体) "游戏实体")
* [SharedComponent(共享组件)](##SharedComponent(共享组件))
* [Pool(对象池)](##Pool(对象池) "对象池说明")
* [Resources(资源)](##Resources(资源) "资源管理")
* [Group(组)](##Group(组) "实体组")


## Single(单例)
    全局单例对象
* API
    * Observer Instance //Observer对象
### 示例
```Csharp
    void Awake()
    {
        Observer.Instance.GameLaunch();
    }
```

## Config(配置)
    框架全局配置

* API
    * Observer SetIsTest(bool)//设置是否是测试版
    * Observer SetResourcesTime(int)//设置资源监测时间,用作资源回收
    * Observer SetFPS(int)//设置游戏帧率
    * Observer SetUseThread(bool)//是否使用多线程
### 示例1
```Csharp
    void Awake()
    {
        Observer.Instance.SetIsTest(false);
        Observer.Instance.SetResourcesTime(180);
        Observer.Instance.SetFPS(60);
        Observer.Instance.SetUseThread(true);
    }
```
### 示例2
```Csharp
    void Awake()
    {
        Observer.Instance.SetIsTest(false)
                         .SetResourcesTime(180)
                         .SetFPS(60)
                         .SetUseThread(true);
    }
```

## GameLaunch(启动)
    启动游戏框架
* API
    * Observer GameLaunch(void)//启动框架
    * Observer Pause(void)//暂停游戏
    * Observer Continue(void)//继续游戏
    * Observer GameOneStep(void)//暂停时候用于一步一步执行
### 示例
```Csharp
    void Start()
    {
        //启动框架
        Observer.Instance.GameLaunch();
        //暂停框架
        Observer.Instance.Pause();
        //继续框架
        Observer.Instance.Continue();
        //单步执行框架
        Observer.Instance.GameOneStep();
    }
```

## [System(系统)](System)
    对游戏中系统操作的公共方法
* API
    * Observer AddSystem([ISystem](System))//添加系统
    * Observer RemoveSystem<ISystem>() //删除系统,目前不完善
### 示例
```Csharp
    void Start()
    {
        //添加系统
        Observer.Instance.AddSystem(new System());
        Observer.Instance.RemoveSystem<System>();
    }
```


## [Entity(实体)](Entity)
    对游戏中实体操作的公共方法
* API
    * [Entity](Entity) CreateEntity(void)//创建一个实体
    * [Entity](Entity) CreateEntity([Entity](Entity))//创建一个带父亲的实体
    * [Entity](Entity) CreateEntityToPool(string)//从对象池中取一个实体
    * [Entity](Entity) CreateEntityToPool(string,[Entity](Entity))//从对象池中取一个实体并设置父亲
    * void SetActive(Entity,bool)//设置实体是否被启用
    
### 示例
```Csharp
    void Start()
    {
        //创建一个没有父亲的Entity
        Entity entity = Observer.Instance.CreateEntity();
        
        //创建一个带父亲的Entity
        Entity entityChild = Observer.Instance.CreateEntity(entity);

        //从对象池中取一个实体
        Entity poolEntity = Observer.Instance.CreateEntityToPool("Test");

        //从对象池中取一个实体
        Entity poolEntityChild = Observer.Instance.CreateEntityToPool("Test",poolEntity);

        //设置实体是否被启用
        Observer.Instance.SetActive(poolEntityChild,false);
    }
```

## SharedComponent(共享组件)

    多个Entity(实体)间共享的组件

* API
    * SharedComponent GetSharedComponent(int)//获取一个共享组件
### 示例
```Csharp
    void Start()
    {
        //创建一个没有父亲的Entity
        Entity entity = Observer.Instance.CreateEntity();

        SharedComponent shared = Observer.Instance.GetSharedComponent(ComponentIds.Test);

        entity.AddSharedComponent(shared);
    }
```


## Pool(对象池)

    对Entity(实体)和Conponent(组件)进行管理

* API
    * Observer CreatePool(string,Entity)//创建一个实体对象池
    * Observer RecoverEntity(Entity,string)//回收一个实体对象
### 示例
```Csharp
    void Start()
    {
        //创建一个没有父亲的Entity
        Entity entity = Observer.Instance.CreateEntity();
        Observer.Instance.CreatePool("test",entity);

        //从对象池中取一个实体
        Entity poolEntity = Observer.Instance.CreateEntityToPool("Test");

        Observer.Instance.CreateEntityToPool(poolEntity,"Test");
    }
```

## Resources(资源)
    对游戏资源进行统一管理

* API
    * Object ResourcesLoad(string,bool)//加载一个资源
    * Observer ResourcesCollect(bool)//对资源进行强行回收
### 示例
```Csharp
    void Start()
    {
        //加载一个资源
        Object obj = Observer.Instance.ResourcesLoad("Prefab",true);
    }
    void OnDestory()
    {
        Observer.Instance.ResourcesCollect(true);
    }
```

## [Group(组)](Group)
    对实体组进行管理

* API
    * [Group](Group) MatchGetGroup([ComponentFlag](ComponentFlag))//获取一个组
    * [Group](Group) MatchGetGroup(params Int64[])//获取一个组
    * [ComponentFlag](ComponentFlag) GetFlag(params Int64[])//获取一个标签
### 示例
```Csharp
    void Start()
    {
        ComponentFlag flag = Observer.Instance.GetFlag(ComponentIds.Test1,ComponentIds.Test2);
        
        Group group = Observer.Instance.MatchGetGroup(flag);

        Group group1 = Observer.Instance.MatchGetGroup(ComponentIds.Test1,ComponentIds.Test2);
    }
```