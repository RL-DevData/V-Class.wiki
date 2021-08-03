# 向引擎发送指令 [外部界面按钮功能实现]
## 内外饰通用部分
`pc.app.fire('SetPlaycanvasData','V260领航版')` 切换车型为V260领航版<br>
`pc.app.fire('SetPlaycanvasData','V260尊贵版')` 切换车型为V260尊贵版<br>
`pc.app.fire('SetPlaycanvasData','V260L长轴距豪华版')` 切换车型为V260L长轴距豪华版<br>
`pc.app.fire('SetPlaycanvasData','V260L长轴距尊贵版')` 切换车型为V260L长轴距尊贵版<br>

`pc.app.fire('SetPlaycanvasData','切换场景')` 在外观则切换到内饰,在内饰则切换到外观<br>

## 外观部分
### 切换颜色
`pc.app.fire('SetPlaycanvasData','水晶白')`<br>
`pc.app.fire('SetPlaycanvasData','星辉银')`<br>
`pc.app.fire('SetPlaycanvasData','石墨灰')`<br>
`pc.app.fire('SetPlaycanvasData','青金蓝')`<br>
`pc.app.fire('SetPlaycanvasData','曜石黑')`<br>
> 切换后所有车型都会切换,不用单独设置.

### 切换轮胎
`pc.app.fire('SetPlaycanvasData', '领航版双5辐')`<br>
`pc.app.fire('SetPlaycanvasData', '领航版双10辐')`<br>

`pc.app.fire('SetPlaycanvasData', '尊贵版5辐')`<br>
`pc.app.fire('SetPlaycanvasData', '尊贵版双10辐')`<br>

`pc.app.fire('SetPlaycanvasData', '长轴距豪华版轮胎A')`<br>
`pc.app.fire('SetPlaycanvasData', '长轴距豪华版轮胎B')`<br>

`pc.app.fire('SetPlaycanvasData', '长轴距尊贵版轮胎A')`<br>
`pc.app.fire('SetPlaycanvasData', '长轴距尊贵版轮胎B')`<br>
> 注意这里没有做分类匹配,调用时需要根据当前车辆型号调整.


## 内饰部分
### 设置颜色
`pc.app.fire('SetPlaycanvasData','INTCOLOR1')` 第一种<br>
`pc.app.fire('SetPlaycanvasData','INTCOLOR2')` 第二种<br>
`pc.app.fire('SetPlaycanvasData','INTCOLOR3')` 第三种<br>
`pc.app.fire('SetPlaycanvasData','INTCOLOR4')` 第四种<br>
> 这里不用判断车辆型号直接设置颜色,会根据当前型号匹配.<br>
> > 注意第三辆车有4个颜色.如果目前设置到第4个颜色,然后切换到其它车型,则自动转为最后一个颜色(也就是第3个)

# 引擎往外发送的指令 [反馈外部界面事件]
> 引擎内使用`window.postMessage({Type:number, PF:string, PS:string}, '*');`的方式往外发送消息.<br>
> > `Type` 表示消息类型.number<br> `PF` 表示第一个参数.string<br> `PS` 表示第二个参数.string<br>
> 
> 外部嵌套可以使用类似:
> ```javascript
> window.addEventListener('message', function (e) {
>    console.log(e.data);
> }
> ```
> 进行监听

## 消息和意义
- `Type`为1时表示点击了引擎内亮点部分的锚点(就是带有i标记的锚点)
> 这时`PF`返回亮点文件的名字,比如xxx.jpg或xxx.gif<br>
> 而`PS`返回亮点的文字描述.<br>

- `Type`为2时表示进入待机动画,外观是路径移动,内饰是旋转.
> `PF`和`PS`参数均为无效.这时如果收到这个消息则将显示的亮点界面隐藏掉(如果有的话).

- `Type`为4时表示切换关卡结束.
> `PF`参数返回完成的关卡,如果是从外观切换到内饰,则完成后参数显示字符`内饰`,反之.<br>
> 通常在进行切换关卡的时候,在点击切换关卡按钮后所有界面隐藏.等待接收到该消息后显示.<br>

- `Type`为5时表示在外观使用了切换车型命令后反馈的消息.
> 可以通过这里获取初始化时的值.<br>
> 第一个参数`PF`返回颜色,比如`石墨灰`<br>
> 第二个参数`PS`返回轮胎型号,比如`领航版双5辐`<br>

- `Type`为6时表示在内饰使用了切换车型命令后反馈的消息.
> 第一个参数`PF`返回颜色编号<br>
> 注意判断颜色编号是number还是string??