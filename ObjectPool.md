ObjectPool 简介

ObjectPool 是BlackFire Framework内部提供的功能模块，其目的是在应用程序开发过程中对于大量可以重复使用的对象进行有效管理，提供产出、回收、释放、锁等基础功能，以降低应用程序对内存的申请和回收频率，提高应用程序运行时的性能。

ObjectPool 设计

![ObjectPool](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/ObjectPool.png)

ObjectPool 使用

1.扩展一个对象类

>下面先这样实现是为了方便懒人使用...

```csharp
    /// <summary>
    /// Unity可回收对象的实现类。
    /// </summary>
    /// <typeparam name="T">对象类型。</typeparam>
    public abstract class UnityObject<T> : ObjectPool.ObjectBase where T : Object
    {
        /// <summary>
        /// 构造方法。
        /// </summary>
        /// <param name="target">目标对象实例。</param>
        public UnityObject(T target)
        {
            Target = target;
        }

        /// <summary>
        /// 目标对象实例。
        /// </summary>
        public T Target { get; private set; }

        /// <summary>
        /// 对象被回收事件。
        /// </summary>
        protected override void OnRelease()
        {
            base.OnRelease();
            GameObject.DestroyImmediate(Target);
        }

    }

```
>好了，这才是我们需要用到的对象类...^_^

```csharp

    public sealed class TestObject : UnityObject<GameObject>
    {
        public TestObject(GameObject target) : base(target) { }


        protected override void OnSpawn()
        {
            base.OnSpawn();
            Target.SetActive(true);
        }

        protected override void OnRecycle()
        {
            base.OnRecycle();
            Target.SetActive(false);
        }

        protected override void OnLock()
        {
            base.OnLock();
            Target.name = Target.name.Replace("0:|Lock  ");
        }

        protected override void OnUnlock()
        {
            base.OnUnlock();
            Target.name = Target.name.Replace("0:|Unlock");
        }

    }

```


2.创建对象池

```csharp
    var testPool = ObjectPool.CreatePool("TestPool");
```

3.绑定工厂实现
```csharp
    testPool .PoolFactoryBinder.AddBinding(typeof(TestObject),()=>new TestObject(new GameObject("Unlock  /  Spawn From Test Pool  "+System.DateTime.Now.ToLongTimeString())));
```

4.产出对象
```csharp
                var obj = testPool .Spawn(typeof(TestObject)) as TestObject;
```

5.回收对象
```csharp
                testPool .Recycle(m_FirstSpawnObj);
```

6.加锁对象
```csharp
                testPool .Lock(m_FirstSpawnObj);
```

7.解锁对象
```csharp
                testPool .UnLock(m_FirstSpawnObj);
```

8.释放对象
```csharp
                testPool .Release(m_FirstSpawnObj);
```
