## todo ##
1. 在模拟题目的基础上，显示出题目
    1. 题目的定义/数据结构设计
        1.文本：包含tag的类html文本，以便在客户端可以格式化显示，就有点像github的wiki；其中插入“答案”块，指示答案设定位置/答案本身；
    1. 题目回答/判定
1. 服务端发题目的webservice/webAPI
    1. 定义数据结构，封装webAPI[参考‘Getting Started with ASP.NET Web API 2 (C#)’](http://www.asp.net/web-api/overview/getting-started-with-aspnet-web-api/tutorial-your-first-web-api)
    1. View中如何充分利用razor，而不是纯js等编程，参考[Accessing Your Model's Data from a Controller](http://www.asp.net/mvc/overview/getting-started/introduction/accessing-your-models-data-from-a-controller), 可以了解view中访问Model层，利用razor的方便性进行编程，**但是，这样是否将客户端（view），与API绑定太紧，失去采取webAPI的意义（松耦合/跨平台）**
    1. 还是应该利用mvc方式进行基础开发（一个完整的页面应用），未来在提供webAPI为其它平台App提供支持

1. DB
  

2元题目：1题目 vs 1答案 vs 直接可比较判断对错
自动化测试

##coding##
1. SPA(Single Page Application), 本身具备一定的技术复杂性，需要投入时间成本，其实可以放开先；
1. 关于“四则运算”题目问题，一道题包括若干小题，其本质还是应该为“多vs多题目”，即，有多个答案区，需要回答和评判，这样的设计，可以从根本上解决这种题目的数据结构设计问题，保持了面对未来不同题目类型的数据结构一致性；


#卖给美国人，他们不是开始羡慕中国的理科教育吗？#

## 问题/痛点 ##
1. 作业要每天发纸质的卷子等，制作/发放/管理等，都是工作量，且携带困难（对于低年级学生）；
1. 改作业是件体力活，对于老师特别繁重；
1. 家长要监督作业完成情况，改作业，也是体力活；向技术活方向发展；
1. 班级整体情况/个体历史情况的掌握，对于老师/家长而言，都是大概的/不精确的；

##思路##
1. 电子化不能过：多大程度电子化是合适的，特别是小学生本身还需要练习书写；因此，在低年级，###电子化是副食，而非主食###；
1. 出题/判卷是难点：编写题目/试卷，是繁重的工作；（低成本方式，是发送到内地/淘宝/学校，网络招募学生编写/校正）；
1. 配合电子化：出题方式，判卷方式要革新；
1. 这个需求，应该还是巨大的；

##最小实验开发目标##
面向小学数学老师
四则运算题目自动生成（有条件现在下：如十以下加法）
方便快捷的发布题目；
存储练习结果；
进行达标测试，不达标重复练习；
对学生的测试能力，进行分析，提供数据基础；
自动生成/调整（比如题目中的数字）题目，解放老师重复劳动；


1. 四则运算解答（为自动生成答案，减轻出题者劳动）/评判（简单对比）
1. 一道题
1. 一套题
1. 随机自动产生题目（一定限制下，如10以内加法,不必在客户端生成，服务端生成题目为好，还可以保存/编辑）
1. 一页一题，一页多题
1. 微信/web/app
1. cloud web service
1. wechat账户登录
1. 成绩记录

##最简单四则运算##
1. show Item(题目), Answer, Check
1. imput Answer triger Check
1. create a specific page for math
1. onloadpage() to get the Items,
1. define the xml structure for Items
1. 模拟输入方法，为来自一个webservice，输出为xml的题目集合
1. deploy on local mathine, visite the web from diffrent devices
1. deploy on azure
1. 实现webservice
1. css makeup

浏览了一下网络，网络上考题网站有一些，还有免费的（起码表面上），当然也有收费下载的。
考题侧重不同，有的是学生，有的是面向职业考试。
但在线考试方面，还是存在弱点：
1. 答题/判卷：选择题目外的考题的答题/评判方式，还是不智能/简洁，即需要人工改卷；
1. 出题：技术活儿，能实现从纸质扫描/人工智能识别，这样就很有价值；
