# App

目前打算是，一个子域名作为一个App。所有App下的页面都共用一个common.js，和common.styl

可以通过grunt任务来创建一个app

```
grunt newapp -app app名
```

#Page

每一个App下可以有多个页面。每一个页面都有自己的modules.styl和modules.js用来引入模块。

一个page，如果没有route.js，那么将会以page名作一个route，并且默认用index.jade作为模板进行渲染。

若果page有route.js，那么就会使用route.js中注册的路由。

可以通过grunt任务来创建一个page

```
grunt newpage -app app名 -page page名
```

#Module

每一个Module都应给被独立设计，它可以被引入到任何的app的任何的页面中。

要创建一个module，可以执行这个grunt任务

```
grunt newmodule -module module名
```

要在一个page中引入一个module

需要这样：

```
grunt addmodule -app app名 -page page名 -module module名
```

把一个module从一个page中移除，需要这样：

```
grunt rmmodule -app app名 -page page名 -module module名
```

#Gruntfile.js

每次app、page、module的变化，都会触发生成新的Gruntfile.js。因此每次创建新的app、page或者module，都需要重启一下grunt的监听，以便于能够监听到最新文件的变化。