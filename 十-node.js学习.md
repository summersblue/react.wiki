#requirement
http://www.npmjs.com

gcc4.2 or newer
g++ 4.2
python 2.6 or 2.7

查看发行版本 ： cat /etc/redhat-release

查看 gcc rpm -q gcc rpm -q gcc-c++ 
安装 gcct等： yum -y install gcc gcc-c++ kernel-devel
查看python : python -V

最省力的方法用包工具安装： yum -y update
             yum -y groupinstall "Development Tools"




## 源码安装
###下源码
cd /usr/local/src
wget https://nodejs.org/dist/v4.2.4/node-v4.2.4-linux-x64.tar.gz

tar zxvf node-xx.tar.gz
./configure;make;make install
node -v
npm -v

##Mac下安装Nodejs 
升级系统到最新
升级 xcode:
xcode-select -p
xcode-select --install

安装 homebrew
参考文章 http://www.cnblogs.com/zhangran/p/3679333.html
安装node之前
安装homebrew 只需要在terminal 执行:

1
ruby -e "$(curl -fsSkL https://raw.github.com/Homebrew/homebrew/go/install)"
 我是刚开始用mac啊，看到上面的ruby了吧，没错啦，mac osx是自带ruby环境的，还自带python呢，很爽啊。

3. 执行上面命令过程中，会提醒安装xcode的某个工具，听它的，装上呗，按提示来。。。。。安装真慢。。

4. 经过漫长的等待后，安装完成。执行 brew doctor 命令。这是homebrew 完成后必须做的一件事，检查homebrew

各模块是否正常。

ruby -v
2.0
python -v
2.7.6
sudo brew install node git mongodb


##切换node 版本
npm install -g
n 0.10.22

安装Node、Express

1. brew install node . 该命令执行后，自动装好node和npm。

2. 安装express。

　　1.不要以为只是简单的 npm install express -g 。在mac上全局安装要加sudo 。

　　2.不要以为只是简单的sudo npm install express -g。这样安装过程一点问题没有，可express －V就是没有出现

      版本号。 纠结了一天。想到最近express升级到4.x了，不会是这样吧。于是尝试了加版本号的方式。

      执行sudo npm install express@3.0.6 －g。执行express －V OK 成功。反正我也不想装4.x 。-_-#

 

 安装Mongodb

1.用brew安装mongodb之前先把brew升级。 

1
brew update
2. 最简单、直接的方式安装mongodb，会默认安装到 /usr/local/bin 目录中。

1
brew install mongodb 
3. mongodb安装完后需要一个存储数据库内容的目录。

1
mkdir -p /usr/local/data/db            创建一个data/db 目录。
 4. 启动mongodb

1
mongod --dbpath /usr/local/data/db    
 5. 打开一个新的命令行工具，执行 mongo，便进入了mongo命令行操作界面。



## web浏览器代码测试
var http = require('http')
var server = http.createServer(function(req,res){
	res.writeHead(200,{'Content-Type':'text/plain'})
	res.end('Hello Node.js\n')
}

)
server.listen(1337,'127.0.0.1')


console.log('Server running at http://127.0.0.1:1337/')



###模块分类
核心模块  http fs path..
文件模块  var uitl = require('./util.js')
第三方模块 var promise = require('bluebird')





##url
dennydeMacBook-Pro:school denny$ node
> url
{ parse: [Function: urlParse],
  resolve: [Function: urlResolve],
  resolveObject: [Function: urlResolveObject],
  format: [Function: urlFormat],
  Url: [Function: Url] }
> url.parse('http://www.imooc.com/qadetail/82074?t=115725#id_115725')
Url {
  protocol: 'http:',
  slashes: true,
  auth: null,
  host: 'www.imooc.com',
  port: null,
  hostname: 'www.imooc.com',
  hash: '#id_115725',
  search: '?t=115725',
  query: 't=115725',
  pathname: '/qadetail/82074',
  path: '/qadetail/82074?t=115725',
  href: 'http://www.imooc.com/qadetail/82074?t=115725#id_115725' }
> url.parse('http://www.imooc.com:80/qadetail/82074?t=115725#id_115725')
Url {
  protocol: 'http:',
  slashes: true,
  auth: null,
  host: 'www.imooc.com:80',
  port: '80',
  hostname: 'www.imooc.com',
  hash: '#id_115725',
  search: '?t=115725',
  query: 't=115725',
  pathname: '/qadetail/82074',
  path: '/qadetail/82074?t=115725',
  href: 'http://www.imooc.com:80/qadetail/82074?t=115725#id_115725' }
> url.parse('http://www.imooc.com:80/qadetail/82074?t=115725#id_115725',true)
Url {
  protocol: 'http:',
  slashes: true,
  auth: null,
  host: 'www.imooc.com:80',
  port: '80',
  hostname: 'www.imooc.com',
  hash: '#id_115725',
  search: '?t=115725',
  query: { t: '115725' },
  pathname: '/qadetail/82074',
  path: '/qadetail/82074?t=115725',
  href: 'http://www.imooc.com:80/qadetail/82074?t=115725#id_115725' }
> url.parse('http://www.imooc.com:80/qadetail/82074?t=115725#id_115725',true,true)
Url {
  protocol: 'http:',
  slashes: true,
  auth: null,
  host: 'www.imooc.com:80',
  port: '80',
  hostname: 'www.imooc.com',
  hash: '#id_115725',
  search: '?t=115725',
  query: { t: '115725' },
  pathname: '/qadetail/82074',
  path: '/qadetail/82074?t=115725',
  href: 'http://www.imooc.com:80/qadetail/82074?t=115725#id_115725' }

## querystring
> querystring.stringify({name:'scott',course:['jade','node'],from:''})
'name=scott&course=jade&course=node&from='
> querystring.stringify({name:'scott',course:['jade','node'],from:''},',')
'name=scott,course=jade,course=node,from='
> querystring.stringify({name:'scott',course:['jade','node'],from:''},',',':')
'name:scott,course:jade,course:node,from:'
> querystring.parse('name=scott,course=jade,course=node,from=',',')
{ name: 'scott', course: [ 'jade', 'node' ], from: '' }
> querystring.parse('name=scott,course=jade,course=node,from=')
{ name: 'scott,course=jade,course=node,from=' }
> querystring.parse('name=scott,course=jade,course=node,from:',',',':')
{ 'name=scott': '',
  'course=jade': '',
  'course=node': '',
  from: '' }
> querystring.escape('<哈哈>')
'%3C%E5%93%88%E5%93%88%3E'
> querystring.unescape('%3C%E5%93%88%E5%93%88%3E')
'<哈哈>'

#httpd协议先填坑
http客户端发起请求，创建端口
http服务器在端口监听客户端请求
http服务器向客户端返回状态和内容

#HTTP知识填坑之“以慕课网为例分析”
什么是回调？
同步/异布
I/o
单线程/多线程
阻塞/非阻塞
事件
事件驱动
基于事件驱动的回调
事件循环


##HTTP 源码解读之先了解作用域、上下文

##5-8 HTTP源码解读
https://nodejs.org/docs/v0.10.36/api/http.html

https://github.com/joyent/node/tree/v0.12
## HTTP 性能测试 
 apache ab
ab -n1000 -c10 http://localhost:2015/

##HTTP 小爬虫
借助ｈｔｔｐ　ａｐｉ

###事件模块小插曲
http://www.imooc.com/video/8525


[node.js] 解决sublime console中乱码的问题

 var EventEmitter = require('events');
 var life = new EventEmitter();
 life.setMaxListeners(21)
// //addEventListener
function water(who){
	console.log('给' + who + '倒水')
}

 life.on('ask anwei',water)

 life.on('ask anwei',function(who){

	console.log('让' + who +'做饭');
}) 
 life.on('ask anwei',function(who){

	console.log('让' + who +'做饭');
}) 




 life.on('ask anwei',function(who){

	console.log('让' + who +'做饭');
}) 
 

      life.on('求',function(who){

	console.log('to' + who +'买 衣服');
})
         life.on('ask anwei',function(who){

	console.log('to' + who +'walk');
})

 life.removeListener('ask anwei', water);
 console.log(life.listeners('qiu anwei').length);
 console.log(life.listenerCount(life,'qiu anwei'))
var hasConfortListener = life.emit('ask anwei','hanzi')
//var hasLovedListener   = life.emit('求玩',‘妹子’)
var hasPlayedListener =  life.emit('求','妹子')


console.log(hasConfortListener)
console.log(hasPlayedListener)


### request方法

events.js:141
      throw er; // Unhandled 'error' event
      ^
Error: connect ECONNREFUSED 127.0.0.1:80
最后在stackoverflow找到解决方案，这主要由于上一次node.js server进程仍然还在运行没关闭掉,占用了80，所以我们需要杀掉此进程，在mac上操作为：

ps aux | grep node
twer 7668 4.3 1.0 42060 10708 pts/1 Sl+ 20:36 0:00 node server 
twer 7749 0.0 0.0 4384 832 pts/8 S+ 20:37 0:00 grep --color=auto node
从输出可以看见进程PID7668在使用，所以我们必须杀掉这顽固分子，运行kill -9 7668. Ok，一键搞定，可以重新开启server了


源码加讲解。http://www.imlwj.com/blog/?p=55
测试新项目时，记得npm install express body-parser path mongoose underscore moment jade bootstrap
 

#www.imooc.comREACT入门
#1课程介绍

应用场景
1复杂场景下的高性能
2 重用组件库，组件组合
3 "懒"
前置知识
1 JS，CSS基础
2 Sass,Compass,
3 Yeoman,Grunt,Webpack
4 CommonJS,NodeJS
5 Git,GitHub
三点
1 借外力学习 
2 坚持
3 

## React-JSX-Style
JS+XML

--
test.js
<script src="https://facebook.github.io/react/js/jsfiddle-integration-babel.js"></script>

<div id="container">
    <!-- This element's contents will be replaced with your component. -->
</div>
var Hello = React.createClass({
    render: function() {
    var styleObj ={
         color: 'red',
         fontSize: '44px'
        }
        return <div style={styleObj}>Hello {this.props.title}{this.props.name}</div>;
    }
});
 
ReactDOM.render(
	<Hello name="World" title = "Mr" />,
    document.getElementById('container')
 document.getElementById('container').style.paddingLeft = '104px';

);


#301 React-Components-Lifecycle

react.renderComponent()
Mounted:React Components被render解析生成对应的DOM节点，并被插入浏览器DOM结构的一个过程
Updated
setState() or setProps()  --> render() --> Updated
一个mounted的react components被重新render的过程

umounted : React.unmountAndReleaseReactRootNode()
一个mounted的React Components对应的DOM节点被从DOM结构中移除的这样一个过程

每一个状态React都封装了对应的hook函数

Lifecycle
Mounting                  Updating                        unmounting           
getDefaultProps()        componentWillReceiveProps         componentWillUnmount
getInitialState()        shouldComponentUpdate
componentWillMount       true/false
render                    componentWillUpdate
componentDidMount         render
                          componentDidUpdate






