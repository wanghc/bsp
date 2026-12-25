# 基础平台文档

HIS基础平台知识索引，按目录组织。目录与工程模块对应：`base/` 基础平台通用，`cv/` 危急值，`ihd/` HOS 数据迁移，`xc/` 信创版。

## base/ — 基础平台通用

| 文档                                                                                        | 说明                                                    |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [eprmenujs/README.md](base/eprmenujs/README.md)                                           | 菜单挂接 `linkAdmExp` 方法说明：菜单参数配置（`${key}` 占位符清单）与新窗口打开配置 |
| [mwbrowser/README.md](base/mwbrowser/README.md)                                           | 医为浏览器（基于 CEFSharp49 的现代浏览器）                           |
| [mwbrowser2/README.md](base/mwbrowser2/README.md)                                         | 医为浏览器 2 版（基于 CEFSharp109 的现代浏览器）                      |
| [websysserver/README.md](base/websysserver/README.md)                                     | WebsysServer 客户端管理：HTTP 服务接口供浏览器 JS 调用本地服务，含下载更新、静默安装 |
| [xmlpreview/README.md](base/xmlpreview/README.md)                                         | XMLPreView：XML 预览（XML 及数据绘制到 Canvas），支持 IE11 / Chrome |
| [xmlprint/README.md](base/xmlprint/README.md)                                             | XML 打印功能及更新说明（使用 LODOP 打印 XML）                        |
| [xmlprint/DHCPrintByLIS.md](base/xmlprint/DHCPrintByLIS.md)                               | LIS 打印项目更新步骤                                          |
| [xmlprint/LISPrintAPI.md](base/xmlprint/LISPrintAPI.md)                                   | LIS 打印代码理解（各种方法打印）                                    |
| [message/README.md](base/message/README.md)                                               | 消息平台：发送消息接口、消息处理、配置说明、其它接口、常见问题                       |
| [message/MSGActionType.md](base/message/MSGActionType.md)                                 | 消息动作类型：类型维护原则与消息动作汇总                                  |
| [message/SendHelper.md](base/message/SendHelper.md)                                       | 发送工具类 SendHelper：调用流程、JSON 对象/字符串发送                   |
| [message/OtherSend.md](base/message/OtherSend.md)                                         | 消息平台其它消息发送接口                                          |
| [message/WSInterface.md](base/message/WSInterface.md)                                     | 消息平台 webservice 接口                                    |
| [security/infoSysSafetyLevelProtection.md](base/security/infoSysSafetyLevelProtection.md) | 信息安全等级保护测评处理（防注入等安全项）                                 |
| [util/IRIS-Encrypt.md](base/util/IRIS-Encrypt.md)                                         | IRIS 加密接口说明                                           |
| [util/IRIS-Encrypt-Deploy.md](base/util/IRIS-Encrypt-Deploy.md)                           | 加密服务部署说明（环境要求与部署步骤）                                   |
| [util/IRIS-Job-Util.md](base/util/IRIS-Job-Util.md)                                       | IRIS License 机制说明、JOB 工具优化方案与常见问题                     |

## cv/ — 危急值

| 文档                                                    | 说明                    |
| ----------------------------------------------------- | --------------------- |
| [criticalvalue/README.md](cv/criticalvalue/README.md) | 危急值管理平台（内含内部调用接口文档入口） |
| [criticalvalue/api-in.md](cv/criticalvalue/api-in.md) | 危急值管理平台内部接口（接口列表）     |

## ihd/ — HOS 数据迁移（IHD）

| 文档                                                                                                                                                             | 说明                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| [hosihd/HOSIHD - Implementation SOP.md](ihd/hosihd/HOSIHD%20-%20Implementation%20SOP.md)                                                                       | HOS 数据迁移平台实施操作手册  |
| [hosihd/HOSIHD - Business Data Import and Integration Specificatio.md](ihd/hosihd/HOSIHD%20-%20Business%20Data%20Import%20and%20Integration%20Specificatio.md) | IHD 产品组业务数据导入对接规范 |

## xc/ — 信创版

| 文档 | 说明 |
| --- | --- |
| [dev/README.md](xc/dev/README.md) | 信创版开发备忘录（按日期的开发记录） |
| [dev/backend/README.MD](xc/dev/backend/README.MD) | 信创版后台方法说明（登录信息、线程缓存、Redis 缓存等） |
| [dev/front/README.md](xc/dev/front/README.md) | 信创版前端公共方法说明（HISUI 引入、头菜单/会话/表单、$ipost/$iget 等） |
| [dev/db-rule.md](xc/dev/db-rule.md) | 数据库兼容性规则：冗余参数、数据类型兼容、表设计、语法兼容写法 |

## 维护约定

- 新增文档放到对应模块目录（`<模块>/<主题>/README.md`），并同步在本索引表格中登记一行。
- 文档仓库独立于前后台工程仓库；`docs/bsp` 提交后推到内网 GitLab。
