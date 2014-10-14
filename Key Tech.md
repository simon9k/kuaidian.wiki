2014/9/6 asp.net Identity

App must have authentication system, asp.net Identity is the solution which MS provided now.

1.  [web-sites-dotnet-deploy-aspnet-mvc-app-membership-oauth-sql-database](http://azure.microsoft.com/en-us/documentation/articles/web-sites-dotnet-deploy-aspnet-mvc-app-membership-oauth-sql-database/)

1. [Building a simple ToDo application with ASP.NET Identity and associating Users with ToDoes](http://blogs.msdn.com/b/webdev/archive/2013/10/20/building-a-simple-todo-application-with-asp-net-identity-and-associating-users-with-todoes.aspx);this show how to connect Identity info with business info;

1. [Token Based Authentication using ASP.NET Web API 2, Owin, and Identity]
(http://bitoftech.net/2014/06/01/token-based-authentication-asp-net-web-api-2-owin-asp-net-identity/) this show how to make it in single page app.


design:
* store owner can see orders belong to his store only;
* customer can see orders what he make;
* admin can see all;

**1. Web API** 
 1. ? authorization:如何受控访问特定API, MVC的相关实现不错，问题是：前端如果采用非MVC实现问题在哪里；如果采用weibo、wechat登陆又如何？
 1. ? 完整彻底的单元测试；

**2. EF&DB**
 1. ? 发布到Azure的问题：中国Azure需要相关设置；
 1. ? 效率问题

**3. SPA**
 * Bootstrap等技术是否可以应用
 * 最领先的技术是哪些
 * 生成App可行吧：Webview

**4. Mobile(Hybrid) APP**
 * Cordova 方式，build APP based on Html,Jscript,CSS
 * DevExtrem,shencha Ext JS,是这样的高级FrameWork
 * 底层的应该是Jquery mobile, angulrR, Knockout(动态数据显示）,Bootstrap(Responsive Web Design)
 * **Cordova 是彻底依靠Webview吗？那么微软.net MVC的输出的网页也可以用吗?如果是我想象中的纯浏览器抱起来的Hybird APP，应该后天用.net没用问题，但是为什么还要这些Html,Jscript,CSS呢，Cordova不是把这些转换成Native代码了吧。
 * 学习了解Cordova

**5. Cloud: AZuer**
 * 需大量实践
 * Message等技术采用

1. Unit Test & A/B Test
1. Deploy
1. Security


#### 1. create the RESTful **Web API** based on **EF**
* category 
 * merchant include
 * CRUD 
* products
 * CRUD
* productDetail
 * CRUD 

#### 1. img
 1. 上传
 1. 压缩

1. 1. #### 1. Unit Test
1. 1. #### 1. DevExtreme using

[link to me](http://weibo.com/u/2269311303/home?leftnav=1&wvr=5)

搭建一个平台、高效，非常熟练

# Cloud Server
部署到cloud上，降低维护成本、易扩展、AWS首选
how to ? 
   free azure?
   Windows on AWS

#Open source DB, MariaDB

#Web API
    API
    EF 数据库架构

#Visual Studio
  
#SinglePage APP
front end tech
DevExtreme/PhoneJs
responsable web:asp.net上有一个视频提到基本的要点，要尽快掌握。


#GitHub
代码管理、发布管理、知识管理、流程管理
Markdown editor

Android Print
搜索国内网站，发现一些可支持打印的票据打印机；必须开发Android APP啊！