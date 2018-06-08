### Package 简介

Package是BlackFire Framework Unity层提供的一个团队开发人员各自的小模块功能压缩包云端管理器。目的是为了减少团队人员重复利用功能小模块时对自己或其他开发人员的小模块的查找时间，从而提高开发效率。

### Package 设计

![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/Package.png)

### Package 使用

1.zip你的模块文件夹，下面以打包SimpleToggle为例。
>下面将会打包成SimpleToggle.zip文件
![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/ZipModule.png)

2.创建SimpleToggle文件夹，把SimpleToggle.zip移动至改文件夹下，并创建readme.json文件。
![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/ModuleDir.png)

3.编辑readme.json文件。

* classify:该模块的分类，最终会在Assets/BlackFireFramework.Custom/Packages/下面创建对应的分类文件夹，并将该模块解压后的文件夹放入。
* name:模块的名字。
* version:模块对应的版本号。如果有新的版本号，那么下载新的版本模块时会将旧版本模块删除。
* more:更多，这里可以放入对模块的描述，以及一些其他有效信息。

```json
{
  "classify":"UI",
  "name": "SimpleToggle",
  "version": "1.0.0",
  "more": "一个简单的可随意配置On/Off状态时的位置点的Toggle。"
}
```
4.将SimpleToggle文件夹放到与build.exe同一层级进行构建API.json。
![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/PackgesDir.png)

5.双击build.bat进行API.json构建。
![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/BuildAPI.png)

6.将构建完毕的API.json和你的所有模块文件夹上传至服务器，这里以上传到`http://www.0x69h.com/packages/`为例。

7.在Editor中的BlackFire菜单栏中点击Config进行设置，然后点击Save进行配置文件的保存。
![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/WindowConfig.png)

8.在Editor中的BlackFire菜单栏中点击Package进行模块包管理。
![](https://github.com/BlackFire-Studio/BlackFireFramework/blob/wiki/Images/WindowPackage.png)

9.点击Get按钮进行下载。Done!