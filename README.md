# 告警中心模块（社区版）

社区版告警中心（Alert）提供告警接入配置、告警视图、告警处理、事件插件、熔断策略和执行记录。排查一条告警时，可以先在接入记录中确认数据是否被接收，再从告警详情查看上报数据和事件执行情况。

商业版在同一告警中心中增加拓扑、通知订阅、屏蔽策略、AI 对话和工单联动，并向事件编辑器注册额外插件。下表按前端路由和组件注册情况整理，实际可用的操作和插件还取决于后端配置、授权和用户权限。

## 社区版支持的组件与功能

页面入口见 [alert.js](./alert.js)，路由见 [router.js](./router.js)。表中路径位于 `alert.html#` 之后。部分页面通过告警视图、告警类型或列表行进入。

| 组件或功能 | 路由或配置标识 | 支持范围 |
| --- | --- | --- |
| [告警列表与视图](./pages/alert/alert-manage.vue) | `/alert-manage/:view?`、`/catalog-manage` | 按视图查询告警，配置视图目录、显示属性和排序，导出告警或批量调整标签。 |
| [告警详情](./pages/alert/alert-detail-core.vue) | `/alert-detail/:id?` | 查看告警属性、上报数据和事件记录，按权限转交、关闭、重新打开告警或执行自定义动作。 |
| [接入记录](./pages/alert/alert-origin-manage.vue) | `/alert-origin-manage` | 按时间、告警类型、适配器和接入状态查询，查看原始记录与异常信息。 |
| [事件执行记录](./pages/alertaudit/alert-event-audit-manage.vue) | `/alert-event-audit-manage` | 按告警 ID、事件、根插件、执行状态和时间检索，展开查看子记录。 |
| [已删除告警](./pages/alerttrash/) | `/alert-trash-manage`、`/alert-trash-detail/:id?` | 查询已删除的告警，查看删除人、删除时间和告警详情。 |
| [告警类型](./pages/alerttype/)与[告警来源](./pages/alertsource/) | `/alerttype-manage`、`/alertsource-manage` | 管理告警类型及来源，为告警类型配置接入转换插件。 |
| [扩展属性](./pages/attrtype/)与[告警特征](./pages/alertrule/) | `/attrtype-manage`、`/alertrule-manage` | 定义扩展属性，配置关联属性的正则替换规则，用测试数据检查转换结果。 |
| 级别、状态与标签 | `/alertlevel-manage`、`/status-manage`、`/alertmark-manage` | 维护告警级别、处理状态和标记告警所用的标签。 |
| [告警事件与插件](./pages/alertevent/) | `/alertevent-manage/:typeId?`、`/eventplugin-manage` | 按告警类型配置事件、处理插件和子插件，维护事件插件及其分类。 |
| [通知模板](./pages/notifytemplate/)与[自定义动作](./pages/alertaction/) | `/notify-template-manage`、`/alertaction-manage` | 维护通知内容模板和告警处理时可用的动作。 |
| [熔断策略](./pages/breaker/) | `/breaker-policy-manage` | 配置熔断策略及熔断、聚合、恢复时的动作，支持邮件和调用集成，查看策略执行情况。 |
| [MQ 订阅接入](./pages/mq/subscribe/alert-subscribe-config.vue) | `ALERT_SUBSCRIBE_config` | 在 MQ 订阅配置中选择告警类型和接入转换插件，将消息接入告警中心。 |

### 社区版事件插件

[编辑组件](./pages/alertevent/components/edit/index.js)和[只读组件](./pages/alertevent/components/view/index.js)按插件标识匹配。下表列出标识中 `_eventhandler` 前面的部分，例如 `email` 对应 `email_eventhandler`。

| 用途 | 插件标识 | 支持范围 |
| --- | --- | --- |
| 保存与收敛 | `save` | 配置保存时的收敛属性和告警特征。 |
| 条件与调度 | `condition`、`interval`、`cancel_interval` | 按条件执行子插件，设置或取消定时调度。 |
| 分派与状态 | `apply`、`updatestatus`、`close`、`open`、`delete` | 指定处理对象、更新状态、关闭、重新打开或删除告警。 |
| 标签与动作 | `mark`、`unmark`、`action`、`unaction` | 添加或移除标签，配置或取消告警动作。 |
| 对外通知 | `email`、`integration` | 在事件中配置邮件发送或调用集成。 |

## 商业版新增的组件与功能

商业扩展由 `src/commercial-module/alert/import.js` 注册。拓扑、通知订阅和屏蔽策略有独立的管理页面，其他扩展通过告警详情、事件编辑器或流程节点进入。

| 组件或功能 | 路由或扩展标识 | 支持范围 |
| --- | --- | --- |
| 告警拓扑与图元 | `/alerttopo-manage`、`/alerttopo-widget-manage` | 维护图元，编辑和查看告警拓扑。 |
| 通知订阅 | `/alertsubscribe-manage`、`alert-subscribe-audit` | 配置邮件或集成订阅，在告警详情中查看订阅历史。 |
| 屏蔽策略 | `/alertsuppression-manage` | 设置屏蔽时间、匹配条件及受影响的插件类型，查看屏蔽记录和策略修改记录。 |
| 告警 AI 对话 | `alert-ai-chat` | 在告警详情中打开 AI 对话。 |
| 工单联动 | `alertprocess`、`report_task_eventhandler` | 在事件中配置工单上报、服务和字段映射，在流程中展示告警处理节点、工单详情与处理日志。 |
| 脚本处理 | `script_eventhandler` | 编辑脚本，使用测试数据查看转换结果。 |
| 通知订阅插件 | `subscribe_eventhandler` | 在告警事件中使用通知订阅。 |
| 相似告警与向量处理 | `similar_eventhandler`、`vector_eventhandler` | 配置相似度、样本量和匹配后的处理逻辑，另提供向量处理插件。 |
| 调用智能体 | `ai_agent_eventhandler` | 在事件处理过程中调用告警智能体。 |

**接入与通知的区别**  社区版的 MQ 订阅负责把消息接入告警中心。要在特定事件中直接发邮件，可以使用社区版邮件插件。要按订阅配置分发通知并查看订阅历史，则需要商业版通知订阅。

## 安装与使用

本仓库由 `neatlogic-web` 统一构建。首次安装时，在主仓库根目录执行以下命令，保留目录名 `alert`，以便前端识别模块并与后端模块标识对应。示例使用 `develop4.0.0` 分支，其他版本应选择与主仓库匹配的分支。

```sh
git clone -b develop4.0.0 git@gitee.com:neat-logic/neatlogic-web-alert.git src/community-module/alert
```

使用商业扩展时，同时准备 `src/commercial-module/alert`。安装主仓库依赖后，运行 `npm run rs-dev` 启动开发服务，或运行 `npm run rs-build` 构建前端。使用 Vue CLI 的环境可运行 `npm run build`。

## 验证

登录后打开 `alert.html#/alert-manage`，选择已有告警，检查详情中的上报数据和事件记录。若列表中找不到预期告警，可先到接入记录查看接入状态和异常信息，再按告警 ID 查询事件执行记录。
