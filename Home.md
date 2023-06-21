
# extension manager

对一些可能不好理解的概念做一点说明

## 🍬 情景模式

用于对不同的电脑设置不同的情景模式，以打开或关闭特定的扩展。  
当前情景模式的设置，仅保存在本地，不会随账号同步。

## 🍬 规则设置说明

### 1 匹配

可以选择域名匹配或者情景模式匹配，如果选择域名匹配，可以选择使用 `通配符` 或者 `正则表达式` 进行匹配。

`通配符` * 表示任意个字符（包括0个），? 表示任何单个字符

e.g. *baidu.com* 表示包含 "baidu.com" 的 host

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

## 🍬 规则执行的时机

- 浏览器启动
- 情景模式发生变更
- tab 标签页发生切换

## 🍬 权限说明

`读取您的浏览记录`   
目的是读取打开的标签页的中的 URL, 根据当前 URL 中的 host，那进行规则和匹配和执行

> 本插件管理工具不收集任何您的浏览记录，所有的规则判断都在本地运行

[chrome.tabs - Chrome Developers](https://developer.chrome.com/docs/extensions/reference/tabs/ )

`管理您的应用、扩展程序和主题背景`  
用于获取安装的插件列表，并根据规则禁用或者启用指定的扩展

[chrome.management - Chrome Developers](https:The link you provided (developer.chrome.com/docs/extensions/reference/management/) directs to the official documentation for Chrome extensions.





