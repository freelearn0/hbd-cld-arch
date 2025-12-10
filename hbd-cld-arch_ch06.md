# 第六章：构建容器化混合云

在上一章中，我们看到了如何使用**云管理平台**（**CMP**）创建混合云。我相信，当我说使用 CMP 模式进行云爆发用例需要大量的基础设施管道时，你会同意我的观点。

**基础设施管道**意味着修改各种系统中的配置，以便使应用程序组件之间能够通信。

虽然困难，但使用 CMP 肯定是可以实现的，可能需要集成一些代码才能使其工作。

在上一章中，我们在容器中安装 ManageIQ 时也简要提到了容器。容器极其便携，可以在任何有适当内核的地方运行。

有两个主要的容器引擎，Docker 和 Rocket（来自 Core OS）。对于单个容器，管理非常简单；然而，一旦规模扩大，就需要一个容器编排平台，这是不可避免的。

在撰写本书时，红帽公司正在与 CoreOS 进行谈判，以收购他们，因此有可能 Rocket 可能会被红帽的 Project Atomic 所掩盖。

有几个系统可以实现对容器本身的编排。一些例子包括 Kubernetes（也称为 k8s，意为舵手，掌舵船只/船舶的人）、Docker Swarm、Apache Mesos、红帽 OpenShift 等。

# 向容器演进

虽然我们已经看到了一个如何使用容器快速部署某物的孤立例子，但最重要的是理解运行容器中应用程序的需求和能力。

容器提高了不同环境之间以及不同操作系统发行版之间的可移植性，只要我们有一个共同的内核。容器也非常轻量，可以快速启动和关闭。因此，容器是开发具有微服务架构的现代应用程序的首选。

现在，从技术上讲，容器是 Linux 内核提供的命名空间组合（Docker for Windows 在 Windows Server 2016 中推出，之后引入了 Windows 的微内核）。

其中一个主要组件是容器网络，因为容器需要相互通信。在下一节中，让我们谈谈容器网络，因为这将是基于容器的混合云的基础服务。

# 容器网络

最流行的容器网络类型如下：

+   无——没有网络

+   桥接网络

+   主机网络

+   覆盖网络

+   底层网络

这个列表可能对有虚拟化经验的人很熟悉，因为前三个在虚拟化环境中也被广泛使用。

# 无——没有网络

这为容器创建了一个仅包含本地回环适配器且没有分配外部连接的隔离网络命名空间。这用于测试容器。这个特性在 Docker 和 Rocket 中都可用。

# Bridge networking

对于 Docker 来说，桥接情况是正常的。会创建一个内部桥接，所有容器共享这个桥接，这意味着它们可以相互通信，然而容器的 IP 地址并没有暴露给外部。

从外部来看，可以通过网络和端口地址转换将容器服务映射到主机。

![](img/63960179-2a91-4553-ba06-750f478832df.png)

在前面的图中，**容器 1**到**容器 n**都可以相互通信。然而，它们不能外部通信，因此，我们通过物理 NIC 使用 NAT 公开服务。

假设**容器 1**和**容器 2**都在端口 80 上运行 Web 服务器，而**容器 n**在端口 3306 上运行数据库。我们可以这样公开：

| **内部 IP 地址和端口** | **外部 IP 地址和端口** |
| --- | --- |
| 内部 IP-1: 80 | 外部 IP-1:8080 |
| 内部 IP-2:80 | 外部 IP-1:8081 |
| 内部 IP-n:3306 | 外部 IP-1:3306 |

如你所见，容器的端口映射到主机端口，因此内部它们仍然会看到端口 80，但需要不同的端口从外部访问它们。

# Host networking

在这种情况下，不是创建一个新的网络命名空间，而是使用容器运行的主机的命名空间。这提供了巨大的数据传输速度，但可能导致端口冲突。

这仅在我们要隔离其他命名空间但不隔离网络时使用。在先前的例子中，容器将能够访问主机的完整网络堆栈。这仅仅意味着容器就像在同一主机上运行的不同应用程序，并且不能进行端口重复。

# Overlay networking

这用于连接不同的主机。我们可以运行一个覆盖协议，如 GRE，以连接不同的主机。有几个产品在容器环境中执行覆盖网络，例如 Cisco ACI、Contriv、Flannel 等。

![](img/fe137437-d903-4d53-92ea-b82282d399fc.png)

在前面的图中，你可以看到覆盖网络（虚线）在物理网络（连接到交换机）上运行。这允许网络在多个容器主机之间扩展，并使通信成为可能。

# Underlay networking

在这个过程中涉及到物理硬件。这意味着设备与物理交换机进行通信，可以创建一个 VLAN，从而使网络隔离。有两种类型：

+   MAC VLAN：

在这个过程中，容器会获取一个新的 MAC 地址和一个 IP 地址（与主机接口在同一子网中），类似于 Cisco 设备中的子接口概念。

+   IP VLAN：

在这里，容器创建子接口，但它们可以位于完全不同的物理 VLAN 上。这意味着交换机需要了解它们，因此需要一个能够编排物理交换机的系统。

由于底层网络需要在物理网络层上进行修改，因此在企业环境中不常使用，因为许多交换机可能很旧，因此不受支持。

# 容器编排引擎

以下是一些主要的容器编排引擎：

+   Kubernetes (k8s)

+   Mesos

+   Swarm

在这本书中，我们将主要处理 Kubernetes。我们期望以下功能：

+   能够在多个主机上配置/取消配置容器。

+   能够将存储和网络连接到容器。

+   能够将请求路由到容器。

几乎所有平台都提供这项功能，但是，让我们看看 Kubernetes 以及它是如何提供这些功能的。我们选择 Kubernetes 作为示例的原因是，它比市场上的任何其他竞争对手都得到了更广泛的应用，一些云服务提供商甚至直接支持它。例如，Azure 有一个基于 Kubernetes 的 ACE（Azure Container Engine），而 Red Hat 的 OpenShift 平台使用 Kubernetes 作为底层系统。

# Kubernetes 架构

**Kubernetes**是一个基于集群概念的系统。Kubernetes 集群有两种类型的节点。这些是`master`节点和`worker`节点（也称为奴隶节点）。

Kubernetes 中的`master`节点运行三个核心服务：

+   `kube-apiserver`：此服务为主节点提供 API 访问，因此我们可以使用`kubectl`命令与之通信。

+   `kube-controller-manager`：这是系统的核心，负责管理 Kubernetes 执行的活动。

+   `kube-scheduler`：正如其名所示，它找到适当的位置（主机）并拥有足够的资源，以便容器可以运行。

另一方面，`worker`节点有两个服务：

+   `kubelet`：这是一个与主节点（它还与`kube-apiserver`进行通信）通信的 Kubernetes 代理。

+   `kube-proxy`：此服务负责网络，因为它是一个网络代理。

以下图显示了前面提到的组件的架构：

![](img/94362709-380e-45de-9683-1e8474e4ede2.png)

在实际场景中，从控制器（主节点）的角度来看，集群具有高度可用性，并且随着容量需求的增加，从节点（奴隶节点）也会增加。

在为混合云场景设置 Kubernetes 时，最重要的决定是选择覆盖网络层，因为选择一个可能不被所有基础设施提供商支持的网络层将破坏集群间的通信。此外，Kubernetes 将有一个集群联邦功能，这将允许我们构建混合云。

# Kubernetes 的基本概念

现在我们已经看到了 Kubernetes 的架构，让我们来看看一些基本的术语和概念，这些将在部署后期对我们有所帮助，并开始使用 Kubernetes 容器编排系统。

这些是我们需要了解的 Kubernetes 的基本内容：

+   Pod

+   控制器

+   服务

+   卷

+   命名空间

# Pod

**Pod**是 Kubernetes 世界中的最小单元。它代表 Kubernetes 中的一个部署单元。它是由以下组合而成的：

+   一个或多个容器

+   存储资源

+   网络 IP 地址

如果 Pod 中有多于一个容器，它们会使用`localhost`地址（当然，不同容器使用不同的端口）相互通信，并且可以共享卷。

# 控制器

**控制器**通常管理 Pod 及其创建、复制、滚动更新等。控制器有多种类型，其中重要的如下：

+   ReplicaSet/复制控制器：

    +   在任何给定时间运行指定数量的 Pod。大多数高可用性（HA）应用程序都会使用这些，如 Web 服务器等。

+   有状态集：

    +   这些用于需要维护状态的应用程序。这提供了持久存储、网络等功能。当运行数据库等时非常有用。

+   守护集控制器：

    +   用于在所有添加的从属节点上创建 Pod。例如，当我们需要在每个从属节点上运行特定应用程序时，例如，监控/日志收集代理如 logstash，以及分布式文件系统如 glusterfs/ceph 等。

+   部署控制器：

    +   部署创建后，部署控制器会监控部署的状态，并在必要时采取行动。

因此，如果一个应用程序在从属节点上的 Pod 中运行，并且从属节点宕机，如果部署中进行了配置，系统将在幸存的从属节点上启动一个新的 Pod。

# 服务

**服务**是 Kubernetes 暴露 Pod 以供入站流量使用的方式。服务基本上接受流量并将它们路由到 Pod。随着 Pod 的添加/删除，服务不会改变。除了提供入站连接外，它们还向 Pod 提供负载均衡和 DNS 服务。

# 卷

如果你曾经使用过容器，我们知道容器启动时，由于底层的**写时复制（Copy on Write）**机制，它从一个干净的状态开始，这意味着文件是短暂的，并且通常不会被存储。

当 Pod 运行多个容器，或者当 Pod 运行数据库等软件时，这可能会成为一个问题。在这些情况下，数据需要在容器和 Pod 的创建和删除过程中持久化。

为了解决这个问题，Kubernetes 提供了卷（与 Docker 的概念非常相似，但管理更为严格）。Kubernetes 系统创建持久卷，然后将其暴露给 Pod。

Kubernetes 支持以下持久化存储（非详尽列表）：

+   AWS EBS

+   Azure 磁盘

+   Azure 文件

+   Ceph

+   GCE (Google Container Engine) 持久磁盘

+   iSCSI

+   NFS

+   光纤通道

+   vSphere 卷

你可以参考[`kubernetes.io/docs/concepts/storage/volumes/`](https://kubernetes.io/docs/concepts/storage/volumes/)以了解支持的设备。

当创建带有持久卷的 Pod 时，Kubernetes 使用其中一个系统来存储数据，以便卷持久化。

# 命名空间

**命名空间**允许我们在同一个物理集群上运行多个虚拟 Kubernetes 集群，从而使得不同命名空间中的系统可以使用相同的名称。

如果你想知道这可能在哪些情况下有用，考虑这样一个场景：一个中央 IT 团队部署了一个被多个项目团队使用的集群。现在，如果没有命名空间，两个团队不能创建相同的 Pod 名称。我们还可以为命名空间提供配额。

在撰写本书时，Kubernetes 并未作为 SaaS 平台提供服务。这意味着我们需要为多个客户部署多个 Kubernetes 实例，因为它没有所需的 RBAC。如果确实需要，Red Hat OpenShift 为 Kubernetes 添加了它。

下面的图可以帮助理解之前讨论的所有不同组件：

![图片](img/699a6693-b00e-473d-976f-1b96161176e1.png)

前面的图显示了**k8s**集群中的概念。六边形是**工作节点**。其中的圆圈是不同的 Pod。立方体是运行业务逻辑/代码的容器。如果有多个这样的容器，则附加一个持久卷。请注意，没有理由说明**卷**不能在单个容器 Pod 中使用。前面的图仅用于说明。

一组 Pod 通过服务暴露给世界。注意图中显示的 IP 地址，控制器在图中没有显示，因为它们只是监控和管理 Pod。Kubelet 和 Kube-Proxy 也没有显示，但它们将存在于所有节点上。

因此在这种情况下，**用户**将连接到`172.22.6.100`，然后服务将内部将请求发送到其中一个 Pod，容器将处理请求。

# Kubernetes 部署

我们有几种方法可以部署 Kubernetes，其中一些适合生产使用，而另一些则仅用于测试。

在部署 Kubernetes 集群时，你可以参考以下链接以检查适合你的正确解决方案：[`kubernetes.io/docs/setup/pick-right-solution/`](https://kubernetes.io/docs/setup/pick-right-solution/)

然而，在这本书中，我们将使用来自 Canonical 的 Juju 来帮助部署 Kubernetes 集群。我们将简单地看看如何使用适当的 Juju charm 部署一个生产级别的集群，然后我们将部署 Kubefed 以在云之间设置联邦。

# Juju 简介

**Juju** 是一个开源的应用程序建模平台，可在多个云中工作。这个工具与我们的用例非常契合，因为我们正在尝试部署混合云。Juju 需要一台可以作为控制器的机器，我们可以自行部署。我们也可以选择使用来自 Canonical 的托管 Juju 模型，称为 JAAS（Juju as a Service）。

Juju 通过称为 **charms** 的脚本执行其操作。Juju 的 charms 是一组部署我们所需软件的脚本。Charms 是单个软件组件，例如 HAProxy 等。几个 charms 可以捆绑在一起形成一个 Juju 捆绑包（例如，OpenStack、Kubernetes 等），Juju 可以用于在应用程序上执行以下功能：

+   安装软件

+   配置软件（及其依赖关系/关系）

+   升级/更新软件

+   缩放（增加或删除应用程序的更多实例）

系统还有其他功能，如基准测试、执行操作任务和执行健康检查。

请参阅链接 [`jujucharms.com`](https://jujucharms.com) 了解更多关于 Juju 的 charms 以及不同软件可用的不同 charms。

然而，在这本书中，我们更感兴趣的是使用 Juju 部署 Kubernetes。以下表格显示了 Juju 支持的不同云平台，用于 Kubernetes：

| **IaaS 提供商** | **操作系统** | **网络支持** |
| --- | --- | --- |
| AWS | Ubuntu | Flannel, Calico |
| OpenStack | Ubuntu | Flannel, Calico |
| Azure | Ubuntu | Flannel |
| Google Compute Engine | Ubuntu | Flannel |
| Joyent | Ubuntu | Flannel |
| Rackspace | Ubuntu | Flannel |
| vSphere | Ubuntu | Flannel, Calico |

因此，如果我们使用云的组合，那么使用 Juju 是不言而喻的。我们还可以看到 Flannel 是通用的网络系统，并且支持所有平台，因此我们的环境将使用它。

Juju 的架构由一个 **客户端** 组成，我们通过它执行功能，以及一个 **控制器**。**控制器**是为我们想要使用 Juju 系统管理的每个基础设施提供商创建的。如果您使用过配置管理系统，如 Chef，您会看到相同的架构。Juju 客户端类似于 *knife*，而 **控制器**可以与 *chef-server* 相比。

正如我们所提到的，控制器是针对每个云的。这是因为 Juju 执行了额外的功能，如监控等。Juju 还提供了一个仪表板，我们可以使用它来建模不同的应用程序。

![](img/79dc0661-9cae-4838-880e-7c6abc987a34.png)

# 安装 Juju 客户端和引导云

作为部署 Kubernetes 的第一步，我们将在工作站或管理节点上安装 Juju 客户端。Juju 客户端支持多种操作系统。我将在用于云管理的 ***Ubuntu 工作站*** 上安装它。请记住，您可以使用自己的工作站来部署客户端。

为了在 Windows、CentOS 或 Mac OSX 上安装它，请访问以下链接： [`jujucharms.com/docs/2.0/reference-releases`](https://jujucharms.com/docs/2.0/reference-releases).[](https://jujucharms.com/docs/2.0/reference-releases)

安装只是添加存储库并安装 Juju：

```
sudo add-apt-repository ppa:juju/stable
sudo apt update
sudo apt install juju
```

这将安装 Juju 客户端。完成后，我们将初始化我们的 AWS 云并在那里部署 Juju 控制器。我们将为我们的 OpenStack 云执行相同操作。一旦这些完成，我们就可以部署用于联邦的 Kubefed。

为了查看 Juju 支持的所有云，请输入命令 `juju list-clouds` **![](img/2096b49a-ed36-460b-a5c5-1b9124a3bdc0.png)** 在本书编写时，AWS、AWS GovCloud、Azure、Azure China、Cloud Sigma、Oracle、Google、Joyent、Rackspace 等是当前的主要公共云提供商。

OpenStack 和 vSphere 是系统支持的几个私有/定制云之一。

作为下一步，我们将创建我们将与 AWS 云一起使用的凭证：

```
juju add-credential <cloud name>
```

我们将添加我们在其他所有地方使用过的访问密钥和秘密密钥：

![](img/3abf2406-d852-4da4-8014-93004e4a3135.png)

根据云的不同，所需的凭证将有所不同。例如，Google Cloud 需要一个 JSON 文件。

为了检查 Juju 中已存储的凭证，我们执行以下命令：

`juju list-credentials`

云的默认凭证旁边有一个星号 (*)。在此阶段，我们只会看到我们在上一节中添加的 `default-aws-credentials`：

![](img/4070e86d-60c8-4ecf-bda6-b142e4958193.png)

# AWS 云的初始化

一旦凭证被存储，我们必须在 AWS 中创建一个控制器才能开始使用 Juju。初始化 AWS 云的命令如下：

```
juju bootstrap <cloud> <controller name> 
```

因此，我们将执行脚本并等待控制器上线。本质上，系统向 AWS 云发出 API 调用来启动一个实例，然后连接到它，并最终运行配置管理来配置实例：

![](img/181a92ab-b387-4984-a3cd-d1bc774503dd.png)

我们还可以看到在 AWS 云中已经启动了一台机器：

![](img/0b589444-177c-48d9-830b-ca61fd6e168f.png)

现在 Juju 控制器已准备好使用，我们可以部署 Juju 魔法。

# OpenStack 云的初始化

在 Juju 中，我们可以初始化我们的 OpenStack 云，但是我们需要先使用以下命令添加它：

```
juju add-cloud
```

我们可以提供 Keystone 的详细信息并为 OpenStack 云添加凭证：

![](img/ce82d9ae-6638-42e6-b5f9-b0a9c1283c3a.png)

我们还将添加凭证并初始化它：

```
juju add-credential my-devstack 
juju bootstrap my-devstack
```

一旦云被初始化，你将看到 Juju 控制器已经在 OpenStack 系统上创建。

# 使用 GUI 访问 Juju 控制器

Juju 控制器附带一个仪表板，可用于管理 Juju 部署。要查看当前运行的控制器，请执行命令`juju list-controllers`：

![](img/0c0af1be-f8d9-4a68-a87e-a4221e36ebb1.png)

上一张截图显示了我们已经部署的 AWS 控制器。为了访问 GUI，请输入以下命令：

```
juju gui
```

此命令将为您提供登录 GUI 的超链接和用户凭据：

![](img/99c74f0c-0dd3-4b05-9e48-b1003bb9c861.png)

您在上一张图片中看到的控制器详细信息仅用于本书目的，当您阅读时链接将不再有效，因此将不会工作。

此外，请记住 SSL 证书将是自签名的，因此您的计算机不会信任它。一旦我们登录到控制器，我们就可以开始建模和部署应用程序。

注意，使用 Juju 进行建模的细节超出了本书的范围，因此在此处不会涉及：

![](img/504f2df7-7a4b-4bf1-92a5-45dce76ea0d7.png)

仪表板提供了 Juju CLI 的几个功能。

# 使用 Juju 部署 Kubernetes

现在我们已经使 Juju 功能化，我们可以开始在其上部署 k8s 集群。执行此操作的命令如下：

```
juju deploy canonical-kubernetes <other options>
```

以下截图显示了在`默认`控制器上部署 Kubernetes 集群，在我的情况下是 AWS 控制器：

![](img/7a07563e-8263-47c9-a759-4707559bf446.png)

上一张截图已被裁剪以节省空间。请注意，此捆绑包部署了一个包含九个节点的`生产级` Kubernetes 集群。

+   一个节点：用于证书管理的 Easy RSA 服务器

+   三个节点：用于高可用性的 ETCD 集群

+   一个节点：Kubernetes 主节点

+   三个节点：Kubernetes 从节点

+   一个节点：负载均衡器

部署完成后，您可以在 Juju 控制器仪表板上看到连接：

通过访问以下链接了解更多关于此 Juju 捆绑包的信息：[`jujucharms.com/canonical-kubernetes/`](https://jujucharms.com/canonical-kubernetes/)

![](img/6d65ab60-ad96-4dda-a12b-8fc96181bff9.png)

为了查看机器及其 IP 地址，请执行以下命令：

```
juju status
```

这将显示服务器的 IP 地址和实例 ID（请参阅输出裁剪）：

![](img/c767b0d4-9994-4fe4-a78b-b1bc82883d10.png)

在 AWS 上管理 Kubernetes，您可以选择使用诸如 HeptIO Authenticator [`github.com/heptio/authenticator`](https://github.com/heptio/authenticator)之类的项目，它允许我们直接使用 AWS IAM 与 Kubernetes。

# 部署第二个 Kubernetes 实例

由于我们正在构建混合云，我们必须在 OpenStack 环境中使用 Juju 部署第二个 Kubernetes 实例。

在这种情况下，命令类似，但我们需要提及 Juju 的控制器名称和模型名称。在我们的情况下，控制器名称是 OpenStack-RegionOne，模型名称是 default：

```
juju deploy canonical-kubernetes -m my-devstack-RegionOne:default
```

要查找有关控制器数据和模型信息，请执行`juju list-controllers`命令。

现在，请放松并休息，因为节点正在部署到私有云环境中。使用带有 `-m <controller name>:<model name>` 标志的命令 `juju status` 来查看状态：

```
juju status -m my-devstack-RegionOne:default
```

![](img/376b5c07-e082-4187-8a0c-3d157af862e7.png)

集群变为活动状态可能需要几分钟。

如果我们正在处理某个控制器，我们可以切换到它，这样就不需要将 `-m` 标志附加到命令中。

我们可以通过使用命令 `juju switch <controller name>"` 来这样做，这将使该控制器成为默认控制器。

一旦准备就绪，我们可以从 Kubernetes 主机下载 Kubernetes 配置文件并执行命令。

# 连接到 Kubernetes 集群

现在我们已经使用 Juju 创建了集群，我们需要从 Kubernetes 主机复制配置文件。配置文件可以通过 SCP 进行复制。

我将把这些文件复制到安装了 Juju 的 Ubuntu 服务器上。为此，我将创建一个名为 `.kube` 的目录（前面的 `.` 将隐藏文件夹）。

```
juju switch aws 
juju scp kubernetes-master/0:/home/ubuntu/config aws-config
mv aws-config .kube/

juju switch my-devstack
juju scp kubernetes-master/0:/home/ubuntu/config openstack-config
mv openstack-config .kube/
```

因此，基本上，我切换了 Juju 控制器，并从我们拥有的每个 Kubernetes 主机中复制了位于 `/home/ubuntu/config` 位置的文件。

Juju 允许我们在它创建的资源上执行命令。例如，如果我们简单地输入命令 `juju ssh <resource name>`，我们将从 Juju 客户端登录到该资源。正是 Juju 的这一特性，我们用来将文件 SCP 到客户端机器。

我们将这两个文件复制到了我们的隐藏 `kube` 目录中。接下来，我们必须安装 `kubectl` 本身。请记住，`kubectl` 默认安装在 Kubernetes 节点上，因此我们可以在那里简单地使用该命令。然而，请记住，Ubuntu 服务器（或您的工作站）没有 `kubectl`，因此我们必须安装它。

在 Ubuntu 上，我们可以简单地通过输入以下命令来安装它：

```
sudo snap install kubectl --classic
```

请记住，上述命令仅在 "snapd" 安装在 Ubuntu 上时才会生效。 "snaps" 是跨多个 Linux 发行版工作的通用 Linux 软件包。

请参考[`docs.snapcraft.io/core/install`](https://docs.snapcraft.io/core/install)，以找到您正在使用的 Linux 发行版上 snapd 的安装说明。

如果操作系统 / Linux 发行版不支持 snap（如前链接所示），我们可以使用 curl/wget 安装 kubectl 二进制文件。请参阅以下链接以获取安装步骤：[`kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-binary-via-curl`](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-binary-via-curl)

安装完成后，kubectl 需要其配置文件，名为 `config`，位于 `.kube` 目录中，但由于我们有两个，我们将在命令行中传递它们。

我们将执行 `cluster-info` 命令来查看 Kubernetes 集群：

![](img/0ef7d1a3-35fb-42f7-af0b-d7b8bbbacf8b.png)

如我们所见，Kubernetes 集群正在运行。我们现在可以在这个集群上执行 Kubernetes 命令。

# 使用 Kubernetes 进行联邦

我们终于来到了我们一直在等待的书的这一部分，那就是使这两个孤立的 Kubernetes 集群能够相互通信和工作。这是通过一个名为 **KubeFed** 的功能来实现的。

以下链接详细介绍了集群联邦：[`kubernetes.io/docs/tasks/federation/set-up-cluster-federation-kubefed/`](https://kubernetes.io/docs/tasks/federation/set-up-cluster-federation-kubefed/)

在撰写本文时，Kubefed 处于 *beta* 阶段，并且仅由运行尖端技术的公司使用。在这里，我们创建一个新的 Kubernetes 集群，该集群专门用于联邦其他 Kubernetes 集群，而不是托管 Pod。

*联邦*服务（联邦集群中的**服务**）与正常的 k8s 服务非常相似，但它执行以下功能：

+   在加入集群联邦的每个基础集群中部署相同的 Kubernetes 服务。

+   监控这些服务的健康状况。

+   在公共 DNS 提供商（如 Google Cloud DNS、AWS Route 53 等）中管理 DNS 记录，以帮助找到同一集群中的最近服务或最近的集群。

在您的联邦 Kubernetes 集群内部（即，Pod）的客户端将自动在其集群中找到联邦服务的本地分片（如果存在且健康），或者在不同集群中最接近的健康分片。

以下图表将帮助我们理解联邦概念：

![](img/1671feff-03ee-40bd-a442-fe1f8ce474e8.png)

用户与联邦集群交谈，而不是与实际的 Kubernetes 集群交谈，联邦使我们能够拥有一个集群的集群。请注意，为了使其工作，需要配置网络（如 Flannel 的容器网络），联邦集群将为我们管理 DNS。

# 考虑的原因

现在，我们知道 Kubernetes 是什么，以及 Kubernetes 集群的联邦将是什么样子，从架构角度来看，真正的问题是，为什么我们应该考虑它？

以下部分将尝试回答我们的问题。

# 应用迁移 - 避免供应商锁定

拥有一个联邦集群将使我们能够无缝地将应用程序从一个基础设施提供商/数据中心迁移到另一个，只需付出最小的努力。如果我们为此设计（使用全局数据库），我们可以在近乎实时的情况下完成这项工作。这也会使整个迁移过程可脚本化，这意味着我们可以安排它并触发它。

有几个迹象表明，一旦云服务创新达到顶峰，它将成为一个公用事业提供商 - 就像电力和水一样。它将变得标准化，甚至可能像当前的股票市场一样进行交易。

这意味着在第一天可能在云服务提供商 A 上，第二天在云服务提供商 B 上，然后在第三天回到云服务提供商 A。拥有联邦 Kubernetes 集群将肯定有助于实现这个梦想。

在基础设施提供商之间移动的能力也将帮助我们避免供应商锁定，从而使得企业在与基础设施提供商进行成本/支持谈判时能够恢复一定程度的控制权。

# 强制执行策略

拥有联邦 Kubernetes 集群还将允许我们在基础设施提供商之间强制执行策略。Kubernetes 允许在集群之间应用网络和安全策略。

已展示了限制性安全策略的示例——有关 Pod 安全策略的更多信息，请参阅链接[`kubernetes.io/docs/concepts/policy/pod-security-policy/`](https://kubernetes.io/docs/concepts/policy/pod-security-policy/)。虽然 Pod 安全策略超出了本书的范围，但让我们看看其核心结构。

我们从版本和安全策略的类型开始。在所提到的受限示例中，版本是版本 1，beta 1（`v1beta1`）。这很重要，因为根据指定的版本，文件中的不同键将被理解。

![](img/bfc523cd-4150-4584-a90c-882d2c64e929.png)

在策略的下一部分，我们提供了安全策略的元数据。在示例中，我们指定了安全策略的名称，以及注释，这些注释用于指定容器应使用的特定 App Armor 和 Sec Comp 配置文件。

![](img/f852df8b-1ffe-411c-9cc8-d5dbefb3e496.png)

政策的下一部分列出了为了部署 Pod 需要满足的规范。正如我们在示例策略中看到的那样，本节有几个控制项。

![](img/b8fb5780-d272-44b5-b1f1-80b643874947.png)

如我们从文件中看到的那样：

+   我们已禁止系统以`root`身份运行，并禁用了权限提升（使用`privileged`、`allowPrivilegeEscalation`和`runAsUser`）

+   我们允许它以`group-id`从`1`到`65535`运行，这是一个通用用户——请记住，root 的 UID 是`0`

+   我们已允许使用`volumes`开关将所有类型的卷附加到系统上

+   我们没有允许它通过`- hostPID`开关与主机共享 HostPID 命名空间（容器的）

+   我们还禁止容器通过`- hostNetwork`和`hostIPC`开关与主机共享网络和 IPC 命名空间

还有一些其他设置可以指定，例如容器可以引用的主机上的哪些路径等。这允许对不同容器的通信能力进行限制。由于这些能力，这也帮助我们执行合规性和监管政策，如本地和空气隔离的应用程序、环境等。

# 高可用性和应用升级

联邦允许应用程序具有高可用性，因为控制器（副本控制器和部署控制器）可以在云中发生故障时启动一个完整的应用程序。这使得我们免受云提供商不可避免的停机的影响。

这也允许我们升级应用程序（金丝雀升级），这是 Kubernetes 的一个功能，并将其应用于多个公共云提供商。

# 云弹性扩展

这是最重要的混合云用例，我们可以使用公共云来增强私有云/私有数据中心的能力。Kubernetes 联邦允许我们做到这一点。它还帮助我们根据应用程序的可用性和成本需求做出选择。

# 联邦挑战

如果我们不考虑联邦带来的挑战，那么架构决策将不会被视为完整。

+   **公共云数据传输成本**：我经常**开玩笑**地说，云需要从我们这里得到一些东西，要么是数据，要么是金钱。大多数公共云提供商允许免费上传到云（他们正在获取我们的数据），如果数据从云中移出，他们会收费——当我们下载数据时就会这样做。在跨云集群中，由于我们需要在两个基础设施提供商之间移动数据，因此将产生数据传输费用。

+   **可靠性和延迟考虑**：我们都知道，链条的强度取决于最薄弱的环节，在任何应用程序中，当它被传递时，最薄弱的可靠性成为系统的整体可靠性。这与我们为 SLA 所做的计算相同。比如说有两个当事人，各自为他们的单个部分提供 99%的可用性。那么应用程序的可用性将变为 98%（99% * 99%（即，- 0.99 * 0.99）= 0.9801 = 98.01%）。所以组件的数量越多，可靠性就越低。

+   **监控整合**：这对于混合云场景来说是一个重要的问题。由于不同的云提供不同的监控方法和甚至不同的指标，我们需要一种方法来整合它们，以便有效地运营混合云。

# 实现 Kubernetes 联邦

Kubernetes 集群的联邦是通过 kubefed 系统实现的。有关联邦的官方文档可在以下网址找到：[`kubernetes.io/docs/tasks/federation/set-up-cluster-federation-kubefed/`](https://kubernetes.io/docs/tasks/federation/set-up-cluster-federation-kubefed/).

实现 Kubernetes 联邦的要求相当直接：

+   可以用 AP 进行操作的 DNS 提供商——目前支持 Google Cloud Platform 和 AWS Route 53。如果没有，我们可以使用联邦控制器中的`etcd`来托管 DNS。然后我们需要使用适当的 NS 记录将重定向到 DNS 服务器。

+   另一个将安装 kubefed 的 Kubernetes 集群。

我们将使用 Juju 来设置集群。

记住，我们可以使用本章中创建的两个集群，我们只需要创建另一个需要启用联盟的集群。

我们可以在 OpenStack 的另一个项目中创建联盟集群，或者我们可以在另一个 AWS 区域部署它。想法是启动另一个 Juju 控制器。

# 第 1 步 – 设置联盟控制器

这与设置其他控制器的方式类似。在这种情况下，我们将将其启动到本地 LxD 控制器上。然而，您也可以将其启动到 AWS 的另一个区域。可选地，可以向现有控制器添加一个新的模型。在我们的案例中，我们将这样做而不是创建一个新的控制器。

一个 Juju 控制器可以托管多个模型，用于不同类型的工作负载。例如，如果我们需要部署四个不同的 MySQL 实例，我们将需要为它准备四个不同的模型，因为单个 charm 在每个控制器中每个模型只能部署一次。

我们将使用`juju add-model`命令在现有的控制器中创建一个新的模型。

```
 juju add-model federation-kubernetes

```

前面的命令将创建一个新的模型并将其切换到该模型。为了列出所有模型，执行命令`juju models`：

为了切换到不同的控制器/模型对，使用命令`juju switch <controller name>:<model name>`。

我们将使用与之前相同的命令部署 Kubernetes：

```
juju deploy canonical-kubernetes
```

等待一段时间以部署九机集群。使用`juju status`命令监控状态。一旦第三个 Kubernetes 集群设置完成，我们也将下载第三个集群的配置文件。将使用与之前相同的命令：

```
juju scp kubernetes-master/0:/home/ubuntu/config config
mv config .kube/
```

前面的命令将使这成为 Kubectl 命令的默认配置。

# 第 2 步 – 合并 Kubernetes 配置（可选）

在 Kubernetes 集群上工作现在将变得繁琐，因为每次我们在不同的集群上操作时，我们都需要切换配置文件。有一个脚本可以将不同的 Kubernetes 配置合并到一个文件中，我们可以使用`--context`切换来切换它。

`load-kubeconfig`工具可在[`github.com/Collaborne/load-kubeconfig`](https://github.com/Collaborne/load-kubeconfig)找到。该工具可以使用以下命令安装：

```
sudo npm install -g load-kubeconfig
```

安装完成后，我们将添加我们之前获取的两个配置。在加载之前，我们首先需要更改文件中上下文名称。在以下示例中，我们将文件`aws-config`中的`juju-context`和`juju-cluster`替换为 AWS。虽然我们可以手动完成此操作，但以下`sed`命令将帮助我们实现它：

```
sed -i -e "s/juju-cluster/aws/g" \
 -e "s/juju-context/aws/g" \
 .kube/aws-config
```

我们也将对`openstack-config`和`config`（来自联盟集群）文件重复相同的操作。命令如下所示：

```
sed -i -e "s/juju-cluster/openstack/g" \
 -e "s/juju-context/openstack/g" \
 .kube/openstack-config
```

```
sed -i -e "s/juju-cluster/fed-cluster/g" \
 -e "s/juju-context/fed-cluster/g" \
 .kube/config
```

修改后文件将看起来像这样（替换的值被突出显示）：

![图片](img/859c3ffe-3933-44ff-a850-96e520cdc93d.png)

完成后，执行以下命令以合并配置文件：

```
load-kubeconfig .kube/aws-config
load-kubeconfig .kube/openstack-config
```

这将合并配置与`.kube`/`config`文件（请记住，基本文件是从我们刚刚下载的联盟控制器中来的）。因此，我们可以从此使用带有`--context`开关的命令，并传递我们刚刚替换的名称，即 aws、openstack 和 fed-cluster。

我们可以使用以下命令检查我们可用的上下文：

```
kubectl config get-contexts
```

# 第 3 步 - 创建联盟

现在，我们已经准备好创建联盟。在这个过程中，我们首先需要配置 DNS 服务提供商。由于我们将使用一个云无关的 DNS 服务提供商，我们将使用 Core DNS 提供商。

# 创建 DNS 提供商

我们首先切换到联盟集群并启用核心 DNS 系统：

```
juju switch federation-kubernetes
juju config kubernetes-master enable-coredns=True
```

然后，我们将使用`juju status`命令找到具有`etcd`集群的机器的 IP 地址。我们将创建一个名为`dns-config.conf`的文件，内容如下：

```
[Global]
etcd-endpoints = http://<IP of etcd cluster>:2379
zones = federation-test.com
```

# 初始化联盟

我们将使用 DNS 配置初始化联盟。我们需要安装 kubefed 工具来管理集群的联盟。它使用与本章早期使用的相同 snap 插件进行安装：

```
sudo snap install kubefed --classic
```

安装完成后，我们可以使用`kubefed init`命令来配置联盟。我们将传递一些参数：

```
kubefed init federation --host-cluster-context=fed-cluster --dns-provider="coredns" --dns-zone-name="federation-test.com." --dns-provider-config=dns-config.conf 
```

一旦集群准备就绪，我们就可以开始将集群添加到联盟中：

```
kubectl config use-context federation
kubefed join openstack --host-cluster-context=fed-cluster
kubefed join aws --host-cluster-context=fed-cluster
```

这将把集群添加到我们的联盟中。恭喜，我们已经准备好了。现在，我们可以创建 Pod，它们将根据亲和力和反亲和力规则进入两个集群。

# 摘要

现在，我们已经看到了基于 Kubernetes 的混合云的架构和部署模型。请注意，在撰写本书时，它仍然处于预发布阶段。这种方法构建混合云为我们提供了在这个场景中最大的优势。

Kubefed 仍然处于测试阶段，主要在 GKE 上进行测试，并且是目前生产环境中使用的最佳选择之一。在设计联盟集群时需要记住的主要点是：所有应用程序的状态都驻留在实际集群中，联盟支持大约 100 个集群，每个集群支持大约 10000 个节点。

集群可以独立失败，因此故障易于管理。在接下来的几章中，我们将处理混合云的运营以及涉及到的相关概念。
