# 安装
在```/include```可以看到两个文件
## windows.js
- 创建窗口的JavaScript
## ui.css
- 给你的窗口美化。
- css里自带注释
# 使用
## createWindow(html,title,w,h,x,y)
### 创建一个窗口，返回window对象
- html:超文本内容
- title:标题
- w:宽度 ```可省略```
- h:高度 ```可省略```
- x:横坐标 ```可省略```
- y:纵坐标 ```可省略```
### 例子
```javascript
var window = createWindow("<h1>HelloWorld!</h1>","helloworld");
```

## newdownmsg(html)
### 新建下面消息
```不建议使用```在使用过程中会遇到麻烦，除非是写一个类OS或者修改```style```

- html:超文本内容
### 例子
```javascript
newdownmsg("<h1>欢迎</h1>")
```

## __start()

### 开启任务栏，运行后会有开始按钮和开始菜单

- 无参数

### 例子

```javascript
__start()
```

## addmoves()

### 加入移动代码。通常可解决开发时移动的bug

- 无参数

### 例子

```javascript
addmoves()
```

## webkit(url,title,w,h,x,y)

### 创建浏览器浏览网页

- url:超文本内容
- title:标题
- w:宽度 ```可省略```
- h:高度 ```可省略```
- x:横坐标 ```可省略```
- y:纵坐标 ```可省略```

### 例子

```javascript
webkit("#","新建系统")
```
## Windows对象
- 对象.eleid 窗口id
- 对象.hwn 句柄
- 对象.upboardid 顶栏id
- 对象.changeTitle(text) 改标题
- 对象.write(html) 写窗口
- 对象.hide() 隐藏窗口
- 对象.show() 显示窗口
- 对象.biggest() 最大化
- 对象.middle() 平常化
- 对象.delete() 删掉窗口
- 对象.smallest() 最小化