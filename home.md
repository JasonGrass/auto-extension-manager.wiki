[Extension Manager - Chrome 应用商店](https://chrome.google.com/webstore/detail/extension-manager/efajbgpnlnobnkgdcgcnclngeolnmggp )

一个可以根据规则自动打开或关闭浏览器扩展的工具

## 🍭 功能点1 快速查看、关闭、打开浏览器扩展

![image](https://github.com/JasonGrass/auto-extension-manager/assets/10756994/1312dfa9-c4c1-4536-a694-4d9134443c11)

标题栏：“34/50” 表示总共有50个扩展，34个处于打开的状态  

搜索：支持文字搜索和拼音首字母搜索（在打开弹窗之后，可以通过按下 F 键，快速打开搜索框）

![image](https://github.com/JasonGrass/auto-extension-manager/assets/10756994/e0ffb30f-71f5-427d-86a4-3f904ecc3e23)

设置：打开本扩展的设置页面（在打开弹窗之后，可以通过按下 S 键，快速打开设置界面）

## 🍭 功能点2 设置规则，自动打开或关闭扩展

![image](https://github.com/JasonGrass/auto-extension-manager/assets/10756994/2f7f2553-e04d-43bc-98d8-4b7f0146e45e)

可以根据当前打开的网站或者当前所处的情景模式，自动打开或关闭指定的扩展。


## 对一些可能不好理解的概念做一点说明

### 🍬 情景模式

用于对不同的电脑设置不同的情景模式，以打开或关闭特定的扩展。  
当前情景模式的设置，仅保存在本地，不会随账号同步。

如：
您可以在办公室的电脑上添加并打开“工作”模式，并结合规则设置，打开或关闭部分插件；在家里的电脑上添加并打开“娱乐”模式，结合规则设置，打开或关闭部分插件。
同时，也可以通过弹出窗口中的菜单，随时切换当前的情景模式。


### 🍬 规则设置说明

### 1 匹配

可以选择域名匹配或者情景模式匹配，如果选择域名匹配，可以选择使用 `通配符` 或者 `正则表达式` 进行匹配。

`通配符` * 表示任意个字符（包括0个），? 表示任何单个字符

e.g. `*baidu.com*` 表示包含 "baidu.com" 的 host

### 2 扩展（组）

设置匹配之后，要操作的扩展集合。  
可以通过扩展组的形式指定，也可以直接直接要操作的扩展。

### 3 动作

- 匹配后关闭  
如果满足匹配条件，则禁用在 “扩展（组）” 中设置的插件，禁用之后，不再自动启用。

- 匹配后打开  
如果满足匹配条件，则启用在 “扩展（组）” 中设置的插件，启用之后，不再自动禁用。

- 匹配才关闭  
如果满足匹配条件，则禁用在 “扩展（组）” 中设置的插件，如果不满足，则启用。

- 匹配才打开  
如果满足匹配条件，则启用在 “扩展（组）” 中设置的插件，如果不满足，则禁用。

### 🍬 规则执行的时机

- 浏览器启动
- 情景模式发生变更
- tab 标签页发生切换
- 规则配置发生变更或启用/禁用某个规则

### 🍬 权限说明

- `读取您的浏览记录`   

目的是读取打开的标签页的中的 URL, 根据当前 URL 中的 host，那进行规则和匹配和执行

> 本插件管理工具不收集任何您的浏览记录，所有的规则判断都在本地运行

[chrome.tabs - Chrome Developers](https://developer.chrome.com/docs/extensions/reference/tabs/ )

- `管理您的应用、扩展程序和主题背景`  

用于获取安装的插件列表，并根据规则禁用或者启用指定的扩展

[chrome.management - Chrome Developers](https://developer.chrome.com/docs/extensions/reference/management/ ) 

