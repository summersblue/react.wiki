#开发框架介绍
后台： node,mongodb,express,mongoose,jade,moment.js npm
前台： jquery,bootstrap,bower

本地： less,cssmin,jshint,uglifyjs,mocha,GRUNT

#实战开始

1 需求分析，  

2 项目依赖初始化

3 入口文件编码

4  创建视图
5 测试前端流程

6  样式开发，伪造模板数据
7 设计数据库模型

8  开发后端逻辑

9 配置依赖文件，网站开发结束

#2-1 Node入口文件分析和目录初始化

##项目结构初始化
imooc/
npm init //初始化，出现 jason
npm install express moment  kerberos
npm install jade
npm install mongoose
sudo npm install bower -g

bower install bootstrap

##入口文件编码
var express = require('express')
var app = express()
app.set('view engine','jade')
app.set('port',3000)
app.get('/',function(req,rs){
res.render('index',{title:'imooc'}) //index.jade        
})

// doctype html
// html   
//head
//body
// title #{title}


##创建视图
imooc/
 - node_modules/
 - bower_components/
 - views/
      -index.jade
      -detail.jade
      -admin.jade
      -list.jade
 - app.js

##测试前端流程
-localhost:3000
-localhost:3000/movie/1
-localhost:3000/admin/movie
-localhost:3000/admin/list

#2-2 创建四个jade视图及入口文件中处理

app.js
var express = require('express')
var port = process.env.PORT ||3000
var app = express()
app.set('views','./views')
//app.set('views',path.join(__dirname,'views'))
//app.set('views',__dirname + '\\views')
app.set('view engine','jade')
app.listen(port)

console.log('imooc start on port ' + port)

//index page
app.get('/',function(req,res){

	res.render('index',{
		title: 'imooc 首页'
	})
})

//detail page
app.get('/movie/:id',function(req,res){

	res.render('detail',{
		title: 'imooc 详情页'
	})
})

//admin page
app.get('/admin/movie',function(req,res){

	res.render('admin',{
		title: 'imooc 后台录入页'
	})
})

//list page
app.get('/admin/list',function(req,res){

	res.render('list',{
		title: 'imooc 列表页'
	})
})
---
index.jade
doctype
html
	head
		meta(chartset="utf-8")
		title #{title}
	body
	h1 #{title}
--
#2.3 伪造模板数据跑通前后端交互流程

-Imooc/
  -node_modules/
  -bower_components/
   -views/
           -includes/
                    -header.jade
           -pages/
                   -index.jade
                   -detail.jade
                   -admin.jade
                   -list.jade
          -layout.jade
-app.js


app.js
var express = require('express')
var path = require('path')
var bodyParser = require('body-parser')
var port = process.env.PORT ||3000
var app = express()
app.set('views','./views/pages')
//app.set('views',path.join(__dirname,'views'))
//app.set('views',__dirname + '\\views')
app.set('view engine','jade')
//app.use(bodyParser())
//app.use(bodyParser.urlencoded())
app.use(bodyParser.urlencoded({ extended: false }))  
  
// parse application/json  
app.use(bodyParser.json())  
app.use(express.static(path.join(__dirname,'bower_components')))
app.listen(port)

console.log('imooc start on port ' + port)

//index page
app.get('/',function(req,res){

res.render('index',{
	title: 'imooc 首页',
	movies:[
	{
		title:'机械战警',
		_id:1,
		poster:'http://g1.ykimg.com/05160000530EEB63675839160D0B79D5'},
		{
		title:'机械战警',
		_id:2,
		poster:'http://g1.ykimg.com/05160000530EEB63675839160D0B79D5'},
		{
		title:'机械战警',
		_id:3,
		poster:'http://g1.ykimg.com/05160000530EEB63675839160D0B79D5'},
		{
		title:'机械战警',
		_id:4,
		poster:'http://g1.ykimg.com/05160000530EEB63675839160D0B79D5'},
		{
		title:'机械战警',
		_id:5,
		poster:'http://g1.ykimg.com/05160000530EEB63675839160D0B79D5'}
	]
	})
})

//detail page
app.get('/movie/:id',function(req,res){

res.render('detail',{
title: 'imooc 详情页',
movie:{
doctor:'何里',
country: '美国',
title: '机械战警',
year: 2014,
poster: 'http://g1.ykimg.com/05160000530EEB63675839160D0B79D5',
language: '英语',
flash:'http://player.youku.com/player.php/sid/XNjA1Njc0NTUy/v.swf',
summary: '军火开发商开发的机器人公司'
}
})
})

//admin page
app.get('/admin/movie',function(req,res){

res.render('admin',{
	title: 'imooc 后台录入页',
	movie:{
		title:'',
		doctor: '',
		country:'',
		year: '',
		poster: '',
		flash: '',
		summary:'',
		language:''
	}
	})
})

//list page
app.get('/admin/list',function(req,res){

res.render('list',{
title:'imooc 列表页',
movies:[{
title:'机械战警',
_id:1,
doctor:'何里',
country:'美国',
year:2014,
language:'英语',
flash:'http://player.youku.com/player.php/sid/XNjA1Njc0NTUy/v.swf'
}]
	})
})
  
// 演示代码都在http://www.imlwj.com/blog/?p=55 还有讲解，仔细阅读

#3-1 mongodb模式模型设计及编码 
