# 基于Python+微信小程序的慢性病患者健康管理系统的设计与实现

**项目编号** `A-045`  
**技术栈** Python

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-045，基于Python+微信小程序的慢性病患者健康管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

随着医疗健康信息化建设的推进，医疗机构对业务办理的规范性、数据留痕的完整性以及查询统计的实时性提出了更高要求。在慢性病患者健康管理系统这类场景中，业务通常横跨业务数据、用户、统计等多个环节，参与者既有医护人员与患者，也有移动端用户。

为管理员提供基础数据等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　血压血糖心率记录、健康趋势图表、用药与运动记录、症状日记、医生患者管理、随访计划。

在部署上只依赖 Python 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**系统特点**

- **角色划分**　admin / patient，权限通过登录态与角色字段控制。
- **轻依赖部署**　仅需运行环境 + MySQL，导入 SQL 即可启动，无第三方服务依赖。

本系统以页面浏览为主，用例集中在页面跳转与内容展示，详见第 5 章。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

本系统是微信小程序，业务逻辑分布在页面（Page）与云函数两端，没有自建 Web 服务。因此本章按「全局配置 → 页面实现 → 云函数」的顺序说明。系统共 24 个页面，其中 5 个是 tabBar 主页面，共引用 11 个云函数、13 个数据库集合。

JS 在 data 中维护页面状态，onLoad 拉数据、onPullDownRefresh 下拉刷新、按钮事件通过 setData 更新视图。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（PDO 单例），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。小程序端调用 wx.cloud.callFunction 进入云函数，由云函数访问云数据库并返回结果，客户端不直接持有数据库写权限。

## 界面截图

[![演示视频 00:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/01.jpg)
[![演示视频 01:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/02.jpg)

[![演示视频 01:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/03.jpg)
[![演示视频 01:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/04.jpg)

[![演示视频 01:41](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/05.jpg)
[![演示视频 01:49](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-045/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-045」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
