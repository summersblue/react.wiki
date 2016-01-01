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
npm install express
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
