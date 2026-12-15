# 基于微信小程序的单词记忆智能辅助小程序

**项目编号** `A-255`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-255，基于微信小程序的单词记忆智能辅助小程序」。具体材料以回复为准。

## 项目简介

中学生英语学习面临单词记忆枯燥、效率低下的问题，本项目开发一款趣味性高、操作简单的单词记忆小程序，结合艾宾浩斯遗忘曲线与游戏化机制（积分、勋章、排行榜），支持个性化学习（按教材单元选词、难度调节）和数据可视化（学习进度、正确率统计）。

为管理员提供用户、Friend、Note、图书、记录、Announcement等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　通过后台管理系统进行内容管理和数据统计。
- **用户（学生）**　通过微信小程序进行单词学习。
- 为角色分配菜单权限（隐藏菜单管理选项）。

#### 核心功能

**首页数据看板**

用户统计图表（用户总数、新增用户趋势）。学习数据统计（今日学习人数、学习总词数）。单词统计（词库总量、各词库单词数量分布）。测试统计（测试次数趋势、平均正确率）。打卡统计（每日打卡人数趋势）。反馈统计（反馈处理状态分布）。

搜索功能（按用户名、手机号搜索）。

**单词管理**

搜索功能（按单词、词义、词库搜索）。单词图片上传（图片式意思解释）。

搜索功能（按用户、单词、状态搜索）。

搜索功能（按用户、测试类型、时间搜索）。

快捷入口（学习、复习、测试、打卡）。

闪卡模式（翻转卡片查看释义）。

**艾宾浩斯复习**

基于遗忘曲线的智能复习提醒。复习阶段管理（1天、2天、4天、7天、15天、30天）。

- **状态驱动**　14 个字段使用枚举值表达业务状态（如 users.gender、users.status、word_books.grade），状态流转在服务层集中处理，前端只做展示。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 users、word_books、words）建立索引，17 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（PDO 单例），避免每次请求新建连接。

#### 系统设计

- **小程序端**　微信小程序原生框架。

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/01.jpg)
[![系统界面2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/02.jpg)

[![系统界面3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/03.jpg)
[![系统界面4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/04.jpg)

[![详情页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/05.jpg)
[![系统界面6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/06.jpg)

[![评价管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/07.jpg)
[![系统界面8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-255/08.jpg)

图片来自项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-255」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
