# 第八章：混合云中的 DevOps

企业需要经历的最重要变化之一是用于云运营的工具。虽然大多数传统工具在*基础设施向上*的云中工作，但在*服务向下*的云中，我们可以使用一些额外的工具，以便使其更加容易。

在本章中，我们将处理可用的工具，以便我们能够构建一个 DevOps **持续集成/持续部署**（**CI/CD**）工具链。公共云本身提供了几个工具；然而，当我们处理混合云时，我们需要使用通用工具。

# 开发周期和 DevOps

当创建一个应用程序时，公司会遵循瀑布模型或敏捷项目管理方法。虽然这两种方法在做事方式上都有所变化，但从技术上讲，遵循的步骤并没有那么不同。

每个软件开发周期在技术上包括：

+   收集需求（针对错误或新功能）

+   开发/编码

+   代码集成

+   测试代码

+   部署

![图片](img/eba798ea-9164-4b71-b0cf-9796f25713ee.png)

这是一个循环过程，并持续改进正在编写的软件。瀑布和敏捷在如何执行这些步骤的哲学上有所不同；步骤本身并没有改变。

例如，敏捷开发在整个周期中工作在*sprint*中，通常为两周到四周，而瀑布模型中的开发周期则较长。

现在假设我们必须在短时间内编写代码、集成、测试和部署一个特定的功能，我们肯定会需要自动化和工具。因此，在新编码实践中，它变得更加相关。

Gartner 提出了双模 IT 概念，并创造了两个术语，称为**模式-1**和**模式-2**的开发。虽然模式-1 的哲学非常接近传统的*瀑布模型*开发，但模式-2 类似于*敏捷*，有一个主要区别。我们可以在敏捷方法中创建任何软件，但模式-2 用于创建没有所有答案的软件，这意味着可以使用 sprint 来改变产品策略和/或路线图。

更多信息请参考以下链接： [`www.gartner.com/it-glossary/bimodal/`](https://www.gartner.com/it-glossary/bimodal/)

# 传统的开发阶段

在传统的软件开发过程中，一个典型的软件会经过以下阶段——这不是一个详尽的列表，但提到了所有主要里程碑。请注意，一些组织倾向于添加或删除自己的阶段。

以下知识可以帮助我们理解云的出现以及本章剩余部分将要讨论的工具：

| **阶段** | **描述** | **负责团队/个人** |
| --- | --- | --- |
| 需求收集 | 在这里，收集正在创建的软件的需求并记录下来。 | 开发团队—产品负责人 |
| 架构 | 在这里，制定产品架构，并定义要遵循的代码实践。这也考虑了代码部署架构——运行软件所需的机器数量等。 | 开发团队—应用架构师 |
| 工作分配 | 在这里，要编写的代码库被划分为模块，并分配给不同的团队/人员，以实现并行开发和分配。 | 开发团队—应用架构师/模块负责人 |
| 开发和测试环境申请 | 团队随后申请开发环境。这是生产环境的最简化版本。 | 开发团队—项目经理 |
| UAT 和生产环境申请 | 团队还申请了一个测试环境和**用户验收测试**（UAT）环境。UAT 环境在规格上与生产环境非常接近。 | 开发团队—项目经理 |
| 基础设施配置 | 运维团队为请求的不同环境提供资源。他们执行的功能包括创建虚拟/物理机器、分配网络、创建 DNS 记录和分配负载均衡器。 | 运维团队—网络团队和服务器团队 |
| 平台配置 | 然后，平台团队安装和配置不同环境所需的中间件和平台。例如，在基础设施团队提供的机器上安装和初始化数据库（MySQL、Oracle、MS SQL、Cassandra、MongoDB 等）、应用服务器（Tomcat/JBoss）和 Web 服务器（Apache/IIS）。 | 运维团队—平台团队 |
| 开发 | 这意味着实际编写软件模块的代码。 | 开发团队—开发者 |
| 单元测试 | 这是为了测试每个单元（例如：类、接口、函数）的软件，这些软件通常由开发者和模块整体编写和开发。 | 开发团队—开发者 |
| 集成 | 这是一种活动，当独立开发的各个模块相互集成时。 | 开发团队—开发者 |
| 集成测试 | 这是一种测试，用于检查模块是否能够良好地协同工作，以及它们是否不会相互破坏。这项测试在测试环境中进行。 | 开发团队—测试团队 |
| 部署到 UAT 环境 | 代码已部署到 UAT 环境。 | 运维团队—服务器团队 |
| UAT | UAT 的目的是检查所有组件一起工作的功能；软件的性能、用户体验等都在这里进行测试。 | 开发团队—测试团队/用户 |
| 部署到生产/切换 | 代码部署到生产环境，根据方法——蓝绿部署或金丝雀部署——进行切换。  | 操作团队—服务器团队 |

如我们所见，两个技能差异很大的团队（及其子团队）参与使应用程序成为现实。正如我们在前节中看到的，他们之间有几次交接。

如果我们要列举团队之间的技能和功能，它将如图所示：

![图片](img/4c031b39-a41c-4855-b9c0-7e1e11baffa3.png)

如我们所见，他们共同工作的地方非常少（例如，性能测试），但在大多数情况下，都是交接。

在团队之间穿梭的现象通常被称为**抛代码过墙**，因为大多数时候团队之间的沟通非常少。

在交接过程中出现的损失/误解以及在不同团队之间穿梭所需的时间增加了将软件推出市场所需的时间，从而增加了上市时间。

# 合并不同的团队

我们在前几节中看到了过程和问题，那么理论上简单直接的解决方案是什么？合并两个团队！

然而，团队的技能相当多样化。例如，开发团队更专注于他们开发软件的语言（例如，C#、Python、Java 等），他们的专业知识也在于这个领域。

另一方面，操作团队关注产品，由于他们支持多个开发团队，他们的专业知识在于多个平台和产品，大多数时候来自不同的供应商，例如，操作系统如 Linux、Windows 和 Unix；Web 服务器如 Apache 和 IIS；数据库服务器如 MySQL、MS SQL 和 Oracle；网络如 Cisco 和 Juniper。

因此，自然地，问题是广度，有多个系统，与单一语言的深度编码能力；因此，合并它们并不简单，但似乎是唯一的方法。

现在，考虑解决方案，我们的选项如下：

+   培训开发团队关于基础设施操作

+   培训操作团队关于开发

+   创建一个由两队成员组成的共同团队

现在，我们也可以假设我们可能需要使用前面提到的多个选项。

再稍微思考一下，我们可以得出结论，过渡操作团队的职责将会更容易。因此，如果我们能够将操作的功能**规范化**，它基本上可以分为三种方式：

+   创建基础设施（创建不同的环境）

+   配置基础设施（配置不同的环境）

+   模板化（在不同环境中部署代码）

# 创建基础设施

自从虚拟化技术的引入以来，基础设施正变得更加软件定义，从而有助于我们的目标；然而，仍然有一些以产品为中心的功能渗透进来。

为了弥合这一差距，形成了服务下哲学。这种哲学不仅将基础设施视为可互换的，可以用任何等效的东西替换，而且还将其分解为简化的*乐高积木*，可以使用 API 调用进行配置，并且可以互换使用。

这样，开发者不必担心每个产品的细微差别，服务下平台将负责这些工作。现在，开发者可以请求自己的基础设施，而无需担心它运行在哪个供应商的硬件上，使用了哪种虚拟化层，使用了哪个存储供应商的解决方案等等。

由于这主要面向开发者，因此将基础设施视为*代码*，因此产生了**基础设施即代码**（**IaaC**）或有时简单地**IaC**这一术语，并得到了构思和实施。

IaaC（基础设施即代码）是服务下云的一个显著特征。AWS 有 CloudFormation，OpenStack 有 Heat，Azure 有 Azure 资源管理器模板，而 Google 有它的 Cloud Deployment Manager。

这使我们能够创建基础设施，对其进行版本控制，回滚版本，就像我们对待任何其他软件一样。Amazon CloudFormation 模板的示例可以在[`docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/sample-templates-services-us-west-2.html`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/sample-templates-services-us-west-2.html)找到。

虽然每个云都有自己的 IaC，但我们正在引入 HashiCorp 的**Terraform**（[`www.terraform.io`](https://www.terraform.io)），这是一个多云 IaC 系统，可以与多个云提供商甚至自定义云平台协同工作。

# 配置基础设施

第二个最重要的方面是基础设施的配置。基础设施的配置不仅意味着原始配置，还包括部署编写的软件，执行金丝雀升级、蓝绿部署等等。

配置管理系统帮助我们管理基础设施的配置。有几个系统允许我们管理服务器的配置，其中一些是开源的。

配置管理系统的区别如下：

+   基于代理的，例如，Chef 和 Puppet

+   例如，无代理的，比如 Ansible

这些系统具有抽象配置系统所需实际命令的能力，并使用跨所有不同操作系统的通用语言。

请务必记住，不同的配置管理系统使用不同的语言，例如，Chef 使用 Ruby，Puppet 使用基于 Ruby 的自定义语言，称为 DSL，等等。

作为配置多个操作系统的语言常见用法的示例，请参阅以下 Chef 菜谱的截图，其中菜谱会安装 Apache 软件包：

![图片](img/73366864-1e9a-4aa7-b6a3-bbd00dbc1bf6.png)

如果我们仔细观察，Chef 菜谱会检查其运行的平台，并更改软件包名称。在先前的例子中，它会在 RHEL 和 CentOS 上安装 HTTPD，而在基于 Debian 的 Linux 发行版中，该软件包被称为`apache2`。

现在，假设我们不得不在不使用配置管理软件的情况下完成这项工作，我们必须注意以下两件事：

1.  编写一个 shell 脚本以安装软件；以下是一个安装 Apache 的示例 shell 脚本（与前面的 Chef 菜谱执行完全相同，如下所示）。

1.  创建一个交付和执行机制——我们可以手动操作，或者编写另一个引导脚本，以便将此文件复制到远程服务器并使用 SSH 执行，等等：

```
#!/bin/bash 
# Script to install Apache on multiple Linux Distros 
# Author : Alok A S 
# Version : 0.1 

## Algorithm: Find the platform and install the appropriate package
## We can do that by the lsb_release -a command or by the looking at the *release files in the /etc location 
## If Debian based system, then we will use the apt-get command, else the yum package manager 

cat /etc/*-release | grep -i debian 
if [ $? -eq 0 ]; then 
  echo "Debian Distro Found"
  sudo apt-get install -y apache2 
  exit
fi 

cat /etc/*-release | grep -i redhat 
if [ $? -eq 0 ]; then 
  echo "Redhat Distro Found"
  sudo yum install -y httpd
  exit
fi 
```

正如你所见，所有的责任都在我们身上，这增加了我们犯错的几率。

除了简化安装和配置系统所需的脚本编写和交付之外，配置管理系统还允许安装的不同部分之间共享信息，创建依赖关系，这意味着多个脚本可以逻辑上串联起来执行和执行复杂的功能。

配置管理系统还执行编写配置文件、复制文件和执行 shell 脚本等功能。因此，无论我们是否使用云服务，使用配置管理系统都变得绝对没有必要。

# 模板化

拼图的最后一块是部署已经编写在环境中的软件，但正如你可能已经猜到的，这可以通过配置管理系统本身实现。

那为什么我们还在谈论它呢？我们只是想介绍一些可以帮助我们模板化的新工具，这样我们就可以简单地部署模板到环境中，这使得整个过程可重复。（这样我们就不必每次都从源代码部署。）

在这个列表中的第一个是来自 HashiCorp 的工具**Packer**。这个工具允许我们在各种云上创建定制的*虚拟机模板*，并允许使用各种配置管理软件进行定制。

你需要了解的第二个是 Dockerfile。这个文件用于创建 Docker 容器镜像。如果开发是在容器环境中进行的，Dockerfile 将创建一个*docker 模板*，可以用来部署容器。

# DevOps 或 NoOps

现在我们已经了解了 IaaC 和配置管理系统，下一步自然是要看看企业是如何准备使用这些系统的。企业本质上是在尝试使运维团队变得多余，并将全部责任转交给开发团队，我们称之为 NoOps。

但由于这需要跨一大步，行业决定采取一个中间跳跃，其中将有一个由开发团队和运维团队代表组成的共同团队，但运维团队有使用自动化/编码来创建和交付配置的命令；这被称为 DevOps。

让我们看看传统、DevOps 和 NoOps 模型中的责任矩阵：

![](img/ae0c1597-63fb-4d3d-a5fe-d12639684fbd.png)

| **任务** | **传统** | **DevOps** | **NoOps** |
| --- | --- | --- | --- |
| 应用程序架构 | 开发团队 | DevOps 团队 | 开发团队 |
| 部署架构 | 运维团队 | DevOps 团队 | 开发团队 |
| 部署服务器 | 运维团队 | DevOps 团队—使用 IaC/API 调用 | 开发团队 |
| 应用程序开发 | 开发团队 | DevOps 团队 | 开发团队 |
| 应用程序部署 | 运维团队 | DevOps 团队—使用配置管理/模板创建工具 | 开发团队 |
| 升级 | 运维团队 | DevOps 团队—使用配置管理工具 | 开发团队 |

请务必记住，虽然 NoOps 看起来像是乌托邦状态，但如果目标是敏捷性，大多数企业可能不会渴望达到那里。在 DevOps 和 NoOps 模式下，敏捷性是可比的，因为两者都使用自动化系统。

除了敏捷性之外，如果目标是节省成本（例如，工资成本），那么企业可能会推进到 NoOps 阶段。

还有其他术语，如 DevSecOps 或 SecDevOps，这些术语仅仅表示将安全组件和原则添加到开发阶段本身。

让我们全面查看所有工具在实际操作中的过程：

![](img/b0885142-8da5-442d-a4fb-f2b61d45300a.png)

注意，使用模板化工具不是强制性的。我们可以在 IaaC 模板创建环境后，直接使用配置管理系统交付代码。

在实际场景中，公共云提供商为我们提供了使用 web hooks 和服务的功能，以创建 CI/CD 管道，其中可以提交到仓库（如 GitHub）的代码将被直接拉取到环境中并安装，因此不需要*模板化工具*。

本书已经涵盖了模板化工具，以涵盖大多数可能性。我们还应该知道，公共云提供的几个开发者服务实际上也支持本地系统，从而使其成为天真混合的。

其中一个例子是 AWS CodeDeploy，它使用代理直接将代码从存储库部署到实例（本地或 EC2）上。这可以极大地简化代码的部署方面。

# 使用 Terraform 的 IaaC

有了这些信息，我们知道有几种方法来解决 **开发运维**（**DevOps**）问题，这很大程度上取决于组织的类型、他们使用的流程以及他们开发的应用类型。

然而，我们知道基础设施即代码（IaaC）是部署所需虚拟环境（或堆栈）的绝佳方式。我们还知道每个云服务似乎都有自己的 IaaC 服务和格式。因此，当我们处理混合云时，我们需要创建和管理两组具有不同语法的 IaaC 模板，以便创建它。

在我们的例子中，我们使用 OpenStack 和 AWS 的混合云，我们需要管理 Heat 和 CloudFormation 模板，并且还需要了解这两种 IaaC 模板的细微差别。这成为一个操作挑战，为了解决这个问题，引入了 Terraform ([`www.terraform.io`](https://www.terraform.io))。这个工具既有社区版本也有企业版本。

这个系统通过允许您使用通用语言编写来抽象 IaaC，以便能够在多个云上提供资源，因此非常适合我们的混合云。通过导航到[`www.terraform.io/intro/use-cases.html`](https://www.terraform.io/intro/use-cases.html)阅读它支持的用例。

Terraform 的当前版本支持超过 70 个提供商。您可以在[`www.terraform.io/docs/providers/`](https://www.terraform.io/docs/providers/)查看完整列表：

![图片](img/eb21fc9e-d90b-49bd-934e-c82cdef8ce49.png)

Terraform 中的提供商概念意味着 Terraform 可以对该系统进行 API 调用，从而能够在该系统上提供资源。

例如，Terraform 可以用于在 AWS 上创建 EC2 实例和在 OpenStack 上创建 nova 机器，并在 DNSimple 上为它们创建 DNS 条目。

# 安装 Terraform

安装过程很简单，因为 Terraform 以二进制形式分发，所以我们不需要在我们的端编译它。以下是安装的主要步骤：

+   下载 ZIP 文件

+   解压下载文件

+   将二进制文件放置在您的路径中

由于这是一个管理工具，我们将将其放置在我们用于运行 Juju 脚本的管理服务器上。您可以选择在自己的管理服务器上运行它。我使用的是 Ubuntu 16.04 LTS，以下是为其他一切提供的步骤。您可以在[`www.terraform.io/intro/getting-started/install.html`](https://www.terraform.io/intro/getting-started/install.html)找到说明。

如果您没有管理服务器，您可以从 macOS/Windows PC 上下载 Terraform 并使用它。然而，建议我们将存储 IaC 模板和配置文件的目录（因为它将包含敏感数据——如云的访问/密钥）进行保护和备份。

![图片](img/17fee2c7-f980-4dbf-b142-74f96741a46a.png)

我们创建一个目录并使用 `wget` 下载文件。生成的文件是一个 ZIP 文件，我们使用 `unzip` 命令来解压可执行文件：

```
mkdir terraform
cd terraform

wget \
https://releases.hashicorp.com/terraform/0.11.3/terraform_0.11.3_linux_amd64.zip?_ga=2.70404179.2143567178.1518149145-716135120.1517109232 -O terraformDownload.zip 

unzip terraformDownload.zip 
```

注意，下载链接是从[`www.terraform.io/downloads.html`](https://www.terraform.io/downloads.html)获取的。[链接](https://www.terraform.io/downloads.html)

现在，Terraform 可执行文件已准备好使用，但由于它不在路径中，我们将将其复制到路径中的目录或简单地添加当前目录到路径中。

```
sudo cp terraform /usr/local/bin
```

完成此操作后，我们可以使用 Terraform 命令而无需指定可执行文件的位置。

# 配置和使用 Terraform

Terraform 配置使用 **HashiCorp 配置语言**（**HCL**）并且也可以是 JSON 格式。配置文件通常以 `.tf` 结尾，它们可以用来配置各种事物。

详细了解语法，请阅读[`www.terraform.io/docs/configuration/syntax.html`](https://www.terraform.io/docs/configuration/syntax.html)。

在当前示例中，我们将初始化两个云提供者（AWS 和 OpenStack）并创建一个简单的 IaaC 代码，该代码将在两个云中创建资源。

请参阅[`www.terraform.io/docs/providers/index.html`](https://www.terraform.io/docs/providers/index.html) 了解每个提供者的配置。

我们将为提供者创建两个文件 `prov-os.tf` 和 `prov-aws.tf`。文件名可以是任何东西，只要它们以 `.tf` 扩展名结尾即可。默认情况下，Terraform 将加载当前目录中的所有 `.tf` 文件。

`prov-os.tf` 的内容将包含为我们提供的 OpenStack 提供者配置（使用迄今为止已使用的 DevStack 安装中的相同凭据）：

```
provider "openstack" {
 user_name = "admin"
 tenant_name = "admin"
 password = "pass4adminUser"
 auth_url = "http://10.128.0.3:5000/v2.0"
 region = "RegionOne"
}
```

`prov-aws.tf` 的内容将如下所示：

```
provider "aws" {
 access_key = "<Enter Access Key Here>"
 secret_key = "<Enter Secret Key Here>"
 region = "us-east-1"
}
```

不将访问密钥和密钥保存到脚本中是一种良好的做法。如果脚本在这里找不到它们，脚本将查找 `~/.aws/credentials` 文件。然而，在我们的情况下，我们将其保存在文件中，因为整个目录无论如何都需要得到保护。

我们也可以选择将它们导出到环境变量中，其中 Terraform 正在运行：

`**$ export AWS_ACCESS_KEY_ID="<输入访问密钥>"**`

`**$ export AWS_SECRET_ACCESS_KEY="<输入密钥>"**`

`**$ export AWS_DEFAULT_REGION="us-east-1"**`

一旦创建了提供者，我们可以使用以下命令初始化 Terraform 工作目录：

```
terraform init
```

这将下载提供者插件并将其存储在隐藏文件夹 `.terraform` 中：

![图片](img/9fb38183-63f9-4009-a51c-1752ea545635.png)

完成此操作后，我们就可以创建 IaC 代码了。资源和定义可以在提供者页面找到 [`www.terraform.io/docs/providers/aws/index.html`](https://www.terraform.io/docs/providers/aws/index.html)。

在以下代码中，我们将简单地实例化一台 AWS EC2 机器。在系统中创建一个名为 `example-iaac.tf` 的文件。文件内容如下：

```
resource "aws_instance" "deployment-1" {
 ami = "ami-b374d5a5"
 instance_type = "t2.micro"
}
```

该文件简单地告诉 Terraform 将创建一个类型为 `aws_instance`、名称为 `deployment-1` 的资源，其 AMI ID 和实例类型与文件名中所示相同。

创建后，我们将执行 `terraform plan` 命令，这将告诉我们 Terraform 将执行哪些更改：

![图片](img/97dcc3f4-c535-437e-b41b-843d28de4271.png)

如我们所见，我们可以在资源部分传递多个参数，如网络接口、`subnet_id` 等。有关更多详细信息，请参阅[ https://www.terraform.io/docs/index.html](https://www.terraform.io/docs/index.html)。

验证任务后，执行 `terraform apply` 命令以创建基础设施。

为了更改配置，只需更改此文件并再次执行 `terraform apply` 命令以修改配置。

注意，这只是一个对 Terraform 的简要介绍。Terraform 可以用于创建多个提供者上的多个资源和类型。您还可以观看 HashiCorp 和 AWS 联合举办的关于 Terraform 的联合网络研讨会，网址为 [`www.youtube.com/watch?v=TFLQcgZr0no`](https://www.youtube.com/watch?v=TFLQcgZr0no)。

# 使用 Ansible 进行配置管理

现在，我们已经处理了 IaaC 系统，我们将查看配置管理系统。我们选择 Ansible ([`ansible.com`](http://ansible.com))，仅仅是因为，像 Terraform 一样，它也采用仅客户端模型。

我们将使用相同的管理机器来安装 Ansible。它使用 SSH（Linux）和 WinRM（Windows）登录到它管理的服务器。Ansible 的配置管理定义称为剧本，互联网上有多个剧本可供选择。

# 安装 Ansible

根据操作系统，可以使用 `yum` 或 **aptitude 软件包管理器**（**apt**）安装 Ansible。

由于我们的管理服务器是 Ubuntu，我们将使用以下命令：

```
sudo apt-get install software-properties-common
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible
```

安装 Ansible 后，我们只需修改几个文件即可开始使用它。

# 配置 Ansible 和示例剧本

现在，我们将执行以下步骤：

+   创建一个包含服务器 IP 地址和组名的文件（Ansible 主机文件）

+   创建一个剧本来安装 Apache 并启动它

默认情况下，Ansible 期望在 `/etc/ansible/hosts` 位置找到 Ansible 主机文件，并期望其配置在当前目录中名为 `ansible.cfg` 的文件中。

Ansible 主机文件（`/etc/ansible/hosts`）的内容如下：

```
[sample-group]
10.128.0.3
```

这仅仅意味着有一个名为 `sample-group` 的组，并且它只有一个服务器（`10.128.0.3`）。我们现在将编写一个 playbook 文件来安装 Apache 并启动它。

创建一个 `apache-playbook.yml` 文件：

```
---
- hosts: sample-group
  remote_user: alokshrivastwa
  become: yes
  become_method: sudo
  tasks:
    - name: "Install Apache"
      apt: name={{ item }} state=present
      with_items:
        - apache2

    - name: "Turn on Apache to run on boot"
      service: name={{ item }} state=started enabled=yes
      with_items:
        - apache2

```

我们只是指定了连接到服务器的用户名为 `sample-group`。

我们将执行 `ansible-playbook` 命令来运行这个 playbook。由于我们没有设置无密码 SSH，我们必须使用 `--ask-pass` 开关来提供密码：

```
ansible-playbook apache-playbook.yml -u alokshrivastwa --ask-pass
```

我们将看到 Ansible playbook 成功运行，并且 Apache 已经被安装：

![图片](img/1f47a9ee-8287-48d5-abda-c75574768a3e.png)

通常情况下，我们会使用无密码 SSH 来登录系统。请参考链接 [`medium.com/@visualskyrim/ansible-playbook-deploy-the-public-key-to-remote-hosts-da3f3b4b5481`](https://medium.com/@visualskyrim/ansible-playbook-deploy-the-public-key-to-remote-hosts-da3f3b4b5481) 来部署公钥，以便能够批量部署无密码登录到我们需要管理的服务器上。

Ansible 非常强大，除了用于管理服务器外，还被用于管理网络设备。它甚至可以与 AWS 等云服务一起部署服务器。请阅读完整文档以了解用例以及如何使用它们。

# 摘要

虽然每个组织可能的位置略有不同，但我们工具箱中的工具将帮助我们操作 DevOps 环境和管理风格。提到的工具可以用等效的工具替换，但这一章涵盖了操作架构和模式。

在下一章中，我们将进入操作模式，并讨论混合云的监控和图形方面。
