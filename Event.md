Event 简介

Event是BlackFire Framework内部提供的功能模块，其目的是提供一个有效的中介代理，对任意层级或者同级流程进行有效解耦。

Event 设计

Event的设计采用的是事件主题的形式，其中涉及事件主题的创建者，参与事件主题的发言人还有参与该事件主题的听众们。

![Event](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/Event.png)

> 这里值得注意的是，不论讨论任何主题，总是不能缺少“谁说的”和“说了什么内容”，这是一个源自于生活的设计。

Event 规范

Event 的事件委托采用 EventHandler，事件主题创建者、发布者、监听者都必须标明 Sender (ps:谁触发的事件) 和 EventArgs (ps:触发事件时传递的信息)。

