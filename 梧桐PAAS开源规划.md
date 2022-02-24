

# 梧桐PAAS开源

## 开源和云

- 在过去十年左右的时间里，随着云计算在基础设施、数据和服务等多个层次上的采用，开源的趋势也在同步发展。
- 免费和开源软件是云计算的主要驱动力
- 云提供商严重依赖开源软件，如Linux，以及虚拟化软件，如KVM和Xen
- 开源软件同时提供云提供商和云用户的主要优势是它的部署是免费的
- 一切皆为服务

## 为啥开源

1. 基本依赖于开源软件（`docker`，`k8s`，`rainbond`）
2. 与云原生社区保持同步
3. 联合社区力量一起把梧桐PaaS平台做好
4. 技术驱动助力公司弯道超车的有效途径
5. 构建开源文化

- 拥抱开源
- 开放式交流
- 增强协同
- 促进技术发声

## 如何开源

### 从开源中来

为了避免重复造轮子，首先我们从开源社区选取了一款各方面比较成熟以及符合公司目标的PAAS平台产品，也就是`好雨科技`开源出来的`Rainbond` PAAS平台。

这个PAAS平台主要分为了三个开源项目：

- rainbond
- rainbond-console
- rainbond-ui

### 往开源中走

我们需要PAAS平台也将在rianbond的基础上继续研发和演进，项目的演进方向如下：

| 项目名称       | 项目类型（公开/私有） | 描述                                                         |
| -------------- | --------------------- | ------------------------------------------------------------ |
| wutong         | 公开                  | PaaS平台k8s组件项目，从`goodrain/raingbond`项目fork，是一组将部署于集群端的组件；对于这个项目，我们的目标是实现对集群端组件的功能增强和部分功能的简化，并且修复目前业务流程中发现的问题和bug。 |
| wutong-console | 公开                  | PaaS平台控制面服务组件，作为集群上面一层的控制台api。在认识到`goodrain/rainbond-console`项目的技术选型的局限性和弊端之后，我们将完全重写Console端代码，功能将覆盖`goodrain/rainbond-console`，并添加额外业务api。 |
| wutong-ui      | 公开                  | PaaS平台控制面服务前端项目，兼容`goodrain/raingbond-ui`项目，从`goodrain/raingbond-ui`项目fork，是paas平台的前端ui项目。对于这个项目，我们将基于我们的迭代需求，不断做代码调整。 |

以上三个项目均开源，只有开源，才能让更多人参与进来，让我们的PAAS平台更强大。

### 具体怎么开源

- github上创建开源账号

PAAS团队将使用拓维邮箱创建github组织：`wutong-paas`，PAAS团队中的成员也是用拓维邮箱注册github邮箱，成为`wutong-paas`组织和成员。

- fork `rainbond`代码仓库

将好雨科技开源的`rainbond`，`rainbond-ui`代码仓库fork到`wutong-paas`组织下，分别修改项目名称为`wutong`，`wutong-ui`。

- 功能开发提交

根据PAAS平台的功能需求，开发功能，提交代码。

- 回馈原开源社区

通过提交issue和pr的方式回馈`rianbond`社区。

- 壮大社区影响

通过各种方式宣传社区，例如完善的文档，持续的博文输出，组织群的建立等。

### 构建稳定可持续开发的PaaS平台基础版本，进行国产化适配

-  深入理解`rainbond`关键开源项目架构和源码（持续过程）；
-  积极参与开源社区，对`rainbond`项目核心代码进行BUG修复和功能增强；
-  对`rainbond-console`代码进行重写，完成优化和集成测试；
-  完成PaaS平台与`IDaaS`和`DevOps`的对接设计和开发；
-  对PaaS平台进行国产化适配，构建信创发布版本；
-  完成PaaS开发云资源规划和部署迁移；
-  Devcloud和广东5G智慧教育项目PaaS平台运维支撑和技术支持；
-  制定`rainbond`开源策略和计划。

### rainbond社区代码贡献

| #    | desc                                             | pr状态 | pr链接                                                 | 相关issue                                        |
| ---- | ------------------------------------------------ | ------ | ------------------------------------------------------ | ------------------------------------------------ |
| 1    | Rainbond组件集成PathRewrite功能                  | 已合并 | https://github.com/goodrain/rainbond/pull/1124         | https://github.com/goodrain/rainbond/issues/1125 |
| 2    | Rainbond组件集成PathRewrite功能                  | 已合并 | https://github.com/goodrain/rainbond-console/pull/1006 | https://github.com/goodrain/rainbond/issues/1125 |
| 3    | 修复Redis密码设置不生效问题                      | 已合并 | https://github.com/goodrain/rainbond-chart/pull/1      |                                                  |
| 4    | 修复第三方组件创建导致rbd-worker goroutine泄漏   | 已合并 | https://github.com/goodrain/rainbond/pull/1140         | https://github.com/goodrain/rainbond/issues/1139 |
| 5    | 修复helm仓库创建应用导致rbd-worker goroutine泄漏 | 已合并 | https://github.com/goodrain/rainbond/pull/1144         | https://github.com/goodrain/rainbond/issues/1143 |

