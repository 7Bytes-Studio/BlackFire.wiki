### Log 简介

Log是BlackFire Framework 提供的日志管理功能模块，规范了团队开发日志输出等级、提供了持久化日志文件和异步线程同步输出。

### Log 设计

1.日志等级

```csharp
    public enum LogLevel
    {
        Trace = 0,
        Debug = 1,
        Info = 2,
        Warn = 3,
        Error = 4,
        Fatal = 5
    }
```
