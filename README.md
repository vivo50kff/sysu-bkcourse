# 蓝鲸SaaS开发实战项目

基于腾讯蓝鲸智云平台的SaaS应用开发实战项目，包含三个阶段的迭代开发。

## 项目概述

本项目是中山大学软件开发综合实训课程作业，基于蓝鲸智云平台进行SaaS应用开发。项目从L2阶段的基础主机管理功能开始，逐步迭代开发，最终实现了一个完整的游戏业务主机管理系统，包含主机管理、日志备份、用户行为分析等功能。

## 技术栈

### 前端

- **框架**: Vue 2 + 腾讯MagicBox组件库
- **构建工具**: Webpack
- **Node.js版本**: v16.16.0
- **状态管理**: Vuex
- **路由**: Vue Router

### 后端

- **语言**: Python 3.11.10
- **框架**: Django + blueapps 4.15.8
- **数据库**: MySQL 8.3
- **API调用**: 蓝鲸ESB组件

### 蓝鲸平台

- **CMDB**: 配置管理平台
- **JOB**: 作业平台
- **BKVision**: 图表可视化平台
- **开发者中心**: 应用部署管理

## 项目结构

```
蓝鲸实验2/
├── cmdb-backupend/          # 后端模块
│   ├── config/              # 配置文件
│   ├── home_application/    # 主应用模块
│   │   ├── models.py        # 数据模型
│   │   ├── views.py         # 视图函数
│   │   ├── urls.py          # 路由配置
│   │   └── constants.py     # 常量定义
│   ├── core/                # 核心模块
│   │   └── middleware.py    # 自定义中间件
│   └── blueking/            # 蓝鲸组件
│       └── component/       # ESB组件API
│
├── cmdb-frontend/           # 前端模块
│   ├── src/
│   │   ├── views/           # 页面组件
│   │   │   ├── example1/    # 主机管理页面
│   │   │   ├── example2/    # 主机详情页面
│   │   │   ├── example3/    # 文件查询与备份页面
│   │   │   ├── example4/    # 备份记录页面
│   │   │   └── DashBoard/   # 仪表盘页面
│   │   ├── store/           # Vuex状态管理
│   │   ├── router/          # 路由配置
│   │   └── App.vue          # 主应用组件
│   └── package.json         # 前端依赖配置
│
├── 实验报告-基于配置平台实现游戏业务主机管理.md    # L2实验报告
├── 实验报告-基于JOB作业平台实现游戏主机日志备份.md # L3实验报告
├── 实验报告-基于BKVision图表平台实现游戏业务主机管理.md # L4实验报告
│
├── CMDB - 实验手册.docx     # L2实验手册
├── JOB - 实验手册.docx      # L3实验手册
├── BKVision - 实验手册.docx # L4实验手册
│
└── .gitignore               # Git忽略配置
```

## 三次实验内容

### L2阶段：基于配置平台实现游戏业务主机管理

**实验目标**：掌握蓝鲸CMDB配置平台的使用，实现主机管理功能

**主要功能**：

- 业务列表查询接口
- 集群列表查询接口（联动查询）
- 模块列表查询接口（联动查询）
- 主机列表查询接口
- 主机详情查询接口
- 前端级联选择框实现
- 主机信息表格展示
- 主机详情侧边栏展示

**技术要点**：

- 蓝鲸ESB组件API调用（`get_client_by_request`）
- CMDB接口：`search_business`、`search_set`、`search_module`、`list_hosts_without_biz`
- Vue组件开发：`bk-form`、`bk-table`、`bk-sideslider`
- 级联选择框事件监听（`@change`）

---

### L3阶段：基于JOB作业平台实现游戏主机日志备份

**实验目标**：掌握蓝鲸JOB作业平台的使用，实现文件查询和备份功能

**主要功能**：

- 在JOB平台创建文件查询执行方案
- 在JOB平台创建文件备份执行方案
- 后端文件查询接口（调用JOB API）
- 后端文件备份接口（调用JOB API）
- 备份记录数据库存储
- 备份记录查询接口
- 前端主机选择功能
- 前端文件查询与备份功能
- 前端备份记录展示

**技术要点**：

- JOB API调用：`execute_job_plan`、`get_job_instance_status`、`get_job_instance_ip_log`
- Django模型设计：`BackupRecord`
- 执行方案状态轮询机制
- Python脚本编写（文件查询、文件备份）
- 数据库迁移：`makemigrations`、`migrate`


### L4阶段：基于BKVision图表平台实现游戏业务主机管理

**实验目标**：掌握BKVision图表平台的使用，实现用户行为可视化分析

**主要功能**：

- Django中间件开发（用户行为埋点）
- API请求次数数据模型
- BKVision数据源配置
- 仪表盘创建与配置
- 仪表盘嵌入（iFrame方式）

**四个仪表盘**：

1. API调用类别统计柱状图（CMDB/JOB调用次数）
2. API总调用次数仪表盘
3. 用户备份文件次数统计饼图
4. API调用次数明细折线图

**技术要点**：

- Django中间件：`process_request`方法
- 数据埋点采集设计
- BKVision数据源配置（MySQL）
- 图表配置：指标与维度
- iFrame嵌入技术
- Django ORM：`get_or_create`、`F()`表达式


## 部署说明

### 本地开发环境

1. **前端环境配置**

   ```bash
   # 安装依赖
   npm install

   # 启动开发服务器
   npm run dev
   ```
2. **后端环境配置**

   ```bash
   # 配置环境变量
   # 在 .env 文件中配置数据库连接信息

   # 数据库迁移
   python manage.py makemigrations
   python manage.py migrate

   # 启动后端服务
   python manage.py runserver
   ```
3. **hosts文件配置**

   ```
   127.0.0.1 appdev.ce.bktencent.com
   127.0.0.1 dev.ce.bktencent.com
   ```

### 线上部署

1. **代码推送**

   ```bash
   git add .
   git commit -m "提交信息"
   git push origin master
   ```
2. **蓝鲸开发者中心部署**

   - 导入代码仓库
   - 配置环境变量（`BK_BACKEND_API_PREFIX`、`BKPAAS_JOB_URL`）
   - 部署后端模块
   - 部署前端模块
3. **CORS配置**

   - 在 `config/stag.py`中配置CORS白名单
   - 在开发者中心环境配置中添加CORS白名单

## 环境变量配置

### 前端环境变量

- `BK_BACKEND_API_PREFIX`: 后端API地址前缀

### 后端环境变量

- `BKPAAS_JOB_URL`: JOB平台地址
- 数据库连接信息（本地开发）

## 数据模型

### ApiRequestCount（API请求次数记录）

| 字段          | 类型         | 说明                        |
| ------------- | ------------ | --------------------------- |
| api_category  | CharField    | API类别（CMDB/JOB/Unknown） |
| api_name      | CharField    | API名称                     |
| request_count | IntegerField | 请求次数                    |

### BackupRecord（备份记录）

| 字段                | 类型         | 说明        |
| ------------------- | ------------ | ----------- |
| bk_host_id          | IntegerField | 主机ID      |
| bk_file_dir         | CharField    | 备份目录    |
| bk_file_suffix      | CharField    | 文件后缀    |
| bk_backup_name      | CharField    | 备份文件名  |
| bk_file_create_time | CharField    | 备份时间    |
| bk_file_operator    | CharField    | 备份人      |
| bk_job_link         | CharField    | JOB结果链接 |

## API接口列表

### CMDB相关接口

| 接口             | 说明         |
| ---------------- | ------------ |
| `/biz-list`    | 业务列表查询 |
| `/set-list`    | 集群列表查询 |
| `/module-list` | 模块列表查询 |
| `/host-list`   | 主机列表查询 |
| `/host-detail` | 主机详情查询 |

### JOB相关接口

| 接口               | 说明         |
| ------------------ | ------------ |
| `/search-file`   | 文件查询     |
| `/backup-file`   | 文件备份     |
| `/backup-record` | 备份记录查询 |

## 常见问题解决

### CORS错误

在 `config/stag.py`中添加CORS配置：

```python
CORS_ALLOWED_ORIGINS = [
    "https://apps1.ce.bktencent.com",
]
```

### 中间件无法获取用户名

确保自定义中间件在 `blueapps.middleware.request_provider.RequestProvider`之后注册。

### 仪表盘无法访问

- 确认仪表盘已开启
- 确认应用ID正确
- 使用HTTPS协议

## 项目仓库

- **Gitee**: https://gitee.com/diji5005/sysu-bkcourse

## 参考资料

- [蓝鲸开发者中心](https://bk.tencent.com/)
- [蓝鲸CMDB文档](https://bk.tencent.com/docs/)
- [蓝鲸JOB文档](https://bk.tencent.com/docs/)
- [BKVision图表平台](https://bkvision.ce.bktencent.com/)
- [MagicBox-Vue2组件库](https://magicbox.bk.tencent.com/)
- [Django中间件原理](https://docs.djangoproject.com/)

## 作者

林炜东
学号：23336143
中山大学软件开发综合实训课程

## 许可证

本项目仅用于学习交流，请勿用于商业用途。
