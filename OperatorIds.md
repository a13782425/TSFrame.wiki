# OperatorIds(组件计算ID)

## 目录
* [系统常量](##系统常量)
* [定义常量](##定义常量 "用户定义常量")

## 系统常量
    此常量不可修改
* API
    * Int64 PLAYER_LOW_FLAG//用户低位标签
    * Int64 PLAYER_HIGH_FLAG//用户高位标签
    * Int64 SYSTEM_LOW_FLAG//框架低位标签
    * Int64 SYSTEM_HIGH_FLAG//框架高位标签

    
## 定义常量
    用户或者框架定义常量
### 示例
```Csharp
    /// <summary>
    /// 游戏物体
    /// </summary>
    public const Int64 GAME_OBJECT = (1L << 2) | SYSTEM_LOW_FLAG;
    /// <summary>
    /// 碰撞组件
    /// </summary>
    public const Int64 COLLISION  = (1L << 8) | SYSTEM_LOW_FLAG;
```
    