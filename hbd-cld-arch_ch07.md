# 第七章：使用预构建的混合云解决方案

在最后几章中，我们看到了如何使用 CMP 构建混合云，以及容器化版本。然而，为了使我们更容易采用混合云，一些公司已经创建了一个混合云解决方案。在本章中，我们将探讨我们拥有的不同选项，并权衡我们的选择。

在这里，我们将查看以下主要选项：

+   Azure Stack

+   OpenStack Omni

+   vCloud Air

市场上还有一些其他参与者，但这三个就足以让我们了解这类系统的细节。

# Azure Stack

**Azure Stack**于 2016 年由微软推出，以填补混合云的空白。它是为那些由于合规性或监管要求而无法或不愿迁移到公共云的组织而设计的。

用最简单的话说，它在你自己的私有数据中心/Co-Lo（共址）数据中心提供类似 Azure 的体验。

Azure Stack 仅提供 Azure 提供服务的子集。

以下表格显示了 Azure Stack 提供的服务：

| **类别** | **提供的服务（Azure 术语）** |
| --- | --- |
| 计算 | 虚拟机、服务网格 |
| 数据存储 | 块、表、队列 |
| 网络 | 虚拟网络、负载均衡器、VPN 网关 |
| 管理与安全 | Azure 门户、密钥保管库 |
| 开发者服务 | Azure SDK |
| 互联网和移动 | 逻辑应用、Web 应用、移动应用、API 应用 |

如果你注意的话，这个列表主要是关于 Azure 平台（附带一些 PaaS）的 IaaS 服务。认知服务没有列出，这有一个很好的原因，因为它们将需要大量的计算能力（在后台），这在私有环境中是无法假设的。

# 获取 Azure Stack

Azure Stack 已正式发布。然而，为了运行 Azure Stack，我们需要一些来自预先批准的供应商的集成硬件。在撰写本书时，只有惠普、戴尔和联想已被批准，但思科、Avanade 和其他公司很快将加入。

以下为推荐的硬件规格。你应该知道，我们无法在笔记本电脑上运行它：[`docs.microsoft.com/en-us/azure/azure-stack/azure-stack-deploy`](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-deploy)。[链接](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-deploy)

根据推荐设置，我们需要一台服务器，具有：

+   一个 200 GB 的操作系统磁盘

+   四个磁盘（最小 140 GB，推荐 250 GB）

+   CPU（双插槽 - 最小 12 核心 - 推荐 16 核心）

+   内存（最小 96 GB，推荐 128 GB）

以下视频展示了单个节点 POC 的安装过程：[`channel9.msdn.com/Blogs/azurestack/Microsoft-Azure-Stack-TP1-POC-Deployment-Tutorial`](https://channel9.msdn.com/Blogs/azurestack/Microsoft-Azure-Stack-TP1-POC-Deployment-Tutorial)

从本质上讲，我们下载并解压 Azure Stack 文件，一旦完成基本要求，例如启用 RDP、cookies 等，就可以安装它。

Azure Stack 可以购买两种版本：

+   自行管理

+   托管服务

在前者中，我们必须从支持供应商那里购买硬件，从微软那里购买软件。系统传统上在私有数据中心运行。

另一方面，**托管服务**则更类似于与支持供应商的联合部署。

Azure Stack 运行了一系列微软产品，例如 Hyper-V、SQL 等。因此，我们还需要关注许可证问题。Azure Stack 也提供了两种计划，即 *按需付费* 模式和 *容量* 模式。在下一节中会有更详细的介绍。

这两种模式都通过 **企业协议**（**EA**）进行授权，而按需付费也可以通过 **云服务提供商**（**CSP**）进行授权。

如果系统始终连接到 Azure，则按需付费模式适用于许可证（用于运行 Azure Stack）。然而，如果这不可能实现，则可以根据系统上的物理核心数量获取容量模式许可证。

请参考以下链接获取定价和授权详情：

[`azure.microsoft.com/en-in/overview/azure-stack/how-to-buy/`](https://azure.microsoft.com/en-in/overview/azure-stack/how-to-buy/)

Azure Stack 的详细架构超出了本书的范围，然而 Packt 出版公司有一本名为 **Building Hybrid Cloud with Azure Stack** 的详细书籍，ISBN 为 978-1786466297。

# OpenStack Omni

在这个领域，下一个主要的竞争者是 OpenStack。现在，OpenStack 是云服务中采用最广泛的服务，为多个公共和私有云提供动力，因此它自然成为混合云的候选者。

虽然 OpenStack 默认情况下包括创建仅 OpenStack 混合云所需的所有系统（私有云可以简单地作为新区域添加到 Horizon 控制台中），但它仍然与其他云服务不兼容。

因此，如果我们有一个基于 OpenStack 的私有云和基于 AWS 的公共云，没有第三方 CMP（如我们在第六章 Building a Traditional CMP-Based Hybrid Cloud 中看到的）将无法实现。为了弥合这一差距，Platform9 ([`www.platform9.com`](http://www.platform9.com)) 在 OpenStack 的“大帐篷”治理模型下创建了一个新的项目，称为 **Omni**（[`www.openstack.org/videos/vancouver-2015/the-big-tent-a-look-at-the-new-openstack-projects-governance`](https://www.openstack.org/videos/vancouver-2015/the-big-tent-a-look-at-the-new-openstack-projects-governance)）。

在撰写本书时，OpenStack 治理的 Big Tent 模型正在考虑采用“模块化”治理模型，因此 Big Tent 服务可能会很快发生变化。

OpenStack Omni 允许 OpenStack 环境与 AWS 集成。这同样适用于任何其他情况，其中项目扩展 OpenStack 以能够从 AWS 环境请求和管理资源。

在撰写本书时，Omni 驱动器适用于 AWS 和 GCP，并且仍在为 Microsoft Azure 开发中。

这些概念与 CMP 类似，其中添加了凭证，Omni 系统执行所需的 API 调用。请注意，这些主要也适用于 IaaS 服务。

# 在 DevStack 上安装 OpenStack Omni

Omni 正在作为一个社区项目进行开发，因此我们运行这个项目的方式是通过从 GitHub 的源代码安装（[`github.com/openstack/omni`](https://github.com/openstack/omni)）。然而，为了这本书的目的，我们只需将其添加到我们创建的 `devstack` 环境中即可。

Omni 的安装包括对 Nova、Neutron、Cinder 和 Glance 的修改，以及 Horizon 仪表板。API 密钥和新驱动被注入到系统中，以便 OpenStack 能够与 AWS 和 GCP 一起工作。

然而，在 `devstack` 中使用它仅仅意味着启用 `omni` 插件，并在熟悉的 `local.conf` 文件中设置配置变量，我们曾用它来设置 `devstack`（参考前面的章节）。

步骤如下：

1.  移除正在运行的 `devstack` 实例——它将删除创建并运行的任何虚拟机。

1.  修改 `local.conf` 文件。

1.  运行 `devstack`。

在撰写本书时，脚本中存在一些错误，导致 `devstack` 实例无法正确启动。我们将讨论这些问题以及修复它们的方法，我们还已请求将这些修复合并到上游，因此当您阅读本书时，那些额外的更改将不再需要。

# 移除 DevStack 实例

您需要 SSH 到运行 `devstack` 的服务器，只需将目录更改为 `/devstack/`（如果您跟随了这本书的内容）并执行命令 `./unstack.sh`：

```
alokshrivastwa@instance-1:~$ sudo su 
root@instance-1:/home/alokshrivastwa# su stack
stack@instance-1:/home$ cd /devstack/
stack@instance-1:/devstack$ ./unstack.sh
```

这将运行解栈脚本，并将 DevStack 从系统中移除。另一种简单的方法可能是重启服务器。然而，这**不推荐**，因为它可能不会是 DevStack 的干净关闭，重新堆叠可能会带来一些问题。

# 修改 local.conf 文件

编辑位于`/devstack/local.conf`的`local.conf`文件（如果您已按照本书操作），我们将向其中添加`omni`插件：

```
enable_plugin omni https://github.com/openstack/omni.git
```

完成此操作后，我们还将使用插件来配置不同的服务。在这个例子中，我们将设置`omni`以配置为 AWS，因此我们需要传递 AWS 访问密钥和秘密密钥。我们还可以传递区域和 AZ 名称（如 Omni 的 Git 页面所述）：

```
OMNI_PROVIDER=aws
SECRET_KEY=<Enter your Secret Key>
ACCESS_KEY=<Enter your Access Key>
```

修改文件后，文件应类似于以下内容：

![图片](img/53b95ac0-1ed5-4d1d-ba24-66393cf2a156.png)

# 运行 DevStack

现在可以使用命令`/devstack/stack.sh`启动 DevStack。这将使用 Omni 运行系统。

请查看 Platform9 关于 Omni 项目操作的视频：[`www.youtube.com/watch?v=cceXCjnP-LU`](https://www.youtube.com/watch?v=cceXCjnP-LU).

OpenStack 系统现在将与 AWS 环境进行通信。为了修改密钥，我们必须在 Nova、Cinder、Glance 和 Neutron 的配置文件中进行修改，然后重启服务。

在撰写此书时，OpenStack Omni 的成熟度仍不适合在生产环境中使用，但这可能会根据行业需求在未来发生变化。

# vCloud Air

vCloud Air 于 2013 年初由 VMware 推出，但现在已成为法国云服务提供商 OVH 的一部分。基本上**vCloud Air**是建立在 VMware 技术（如 vSphere 和 vRA - VMware 自己的 vRealize Automation 产品套件）之上的公共云，这是 VMware 自身提供的 CMP 基础设施服务。

系统将公共云的对应部分添加到了基于 vRealize 的私有云设置中。由于底层技术在这两个地方都将使用 VMware，这将使得移动机器和使用相同的模板变得更容易，从而实现混合云。

为了获取更多关于服务提供的详细信息，请导航至：[`www.vmware.com/in/cloud-services/infrastructure.html`](https://www.vmware.com/in/cloud-services/infrastructure.html)

vCloud Air 提供以下服务：

+   灾难恢复

+   数据中心扩展

+   数据中心替换

服务主要是 IaaS，并由 VMware 技术（如 VMware SRM、VMware vSphere、VMware ESXi 等）支持。

# 使用不同的混合云解决方案

如我们所见，一些预构建的混合云解决方案，我们肯定已经理解，这实际上是混合云 CMP 的一个扩展。然而，在这种情况下，CMP 是预构建和预配置的（有时甚至管理），所以功能并没有太大不同。

在了解了我们创建混合云可用的不同选项之后，让我们来看看我们将使用的某些架构模式，以决定哪种解决方案最适合我们。

让我们列举一下我们拥有的选项：

1.  CMP-based - DIY—*Do It Yourself* (第六章，*构建基于传统 CMP 的混合云*)

1.  基于容器的 - DIY—*Do It Yourself* (第七章，*构建容器化混合云*)

1.  基于 CMP 的——预构建（当前章节）

让我们将它们分为两类——基于 CMP 和基于容器的：

| **特性** | **基于 CMP** | **基于容器编排** |
| --- | --- | --- |
| 行动领域 | IaaS、PaaS（有限） | PaaS、DevOps |
| 重点关注 | 控制 | 速度 |
| 用例 | 传统应用 - 单体、多层等 | 以微服务为导向（虽然一个单体可以在容器内运行，但这并不是最理想的使用方式） |
| 成本 | 开源软件成本过高 | 开源软件成本过高 |
| 使用目的 | 启用自助服务，实施常见自动化。 | 消除/自动化基础设施管道，DevOps |
| 学习曲线 | 低到中等 | 高到非常高 |

因此，在大多数传统企业中，基于 CMP 的系统应该绰绰有余。然而，在现代化企业中，试图向微服务架构迈进并启用云爆发，无疑意味着使用容器编排平台。

另一个考虑因素是预构建的解决方案稍微有点贵。然而，它们简化了部署过程，在这方面更容易操作。

# 摘要

总结来说，我们看到了预构建的解决方案主要遵循混合云的 CMP 模型，并且它们可能帮助我们更快地构建混合云并更好地运营它。然而，这种解决方案并非没有锁定风险。

如果我们需要将风险转嫁给供应商，而不是保留在我们自己手中，那么使用预构建的解决方案可能是谨慎的。缺点是我们将陷入解决方案提供的功能。这可能不是大多数组织的缺点，但对于处于技术前沿的组织来说，这肯定会造成伤害。

在接下来的章节中，我们将处理我们构建的混合云的运营，以及可用于服务降级云的不同工具，以及它们可能如何应用于用例。
