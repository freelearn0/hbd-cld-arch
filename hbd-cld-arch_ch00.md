# 前言

本书带我们踏上构建、运营混合云的旅程，同时对其采取非常务实的方法。本书首先定义了云的不同人口统计信息以及需要解决的问题的不同用例。然后介绍了构建混合云的两种模式，一种使用 CMP，另一种使用容器——以及它们各自解决的用例。最后，本书进入运营模式，涉及混合云中的 DevOps、监控和安全考虑等因素。

# 本书面向的对象

这本书的目标读者是云架构师、云解决方案提供商、DevOps 工程师或任何希望了解混合云架构的工作利益相关者。对公共和私有云的基本理解是可取的。

# 本书涵盖的内容

第一章，*介绍混合云*，处理云的定义和人口统计信息，服务下和基础设施上云之间的区别及其示例。

第二章，*混合云——为什么它很重要？*，从混合云的采用统计开始，接着讨论云采用的驱动因素、公共云的好处及其不足。最后，我们介绍了一个混合云案例以及如何利用两者的最佳优势来最大化利益。

第三章，*混合云构建模块*，通过一个 Web 应用的示例介绍了混合云的构建模块，讨论了可能需要混合云的用例，以及如何通过解耦使应用程序适合混合云，以及用于启用混合云的服务。

第四章，*构建基础服务架构*，涵盖了网络、DNS 系统、IAM 系统、应用程序组件的概念，以及为混合云使用选择适当的组件。

第五章，*混合云部署——架构和准备*，涵盖了 AWS 的概念、构建 AWS 环境、OpenStack 环境的基本设计、设置 DevStack 以及云环境之间的连接性。

第六章，*构建基于传统 CMP 的混合云*，从 AWS 的存储网关和混合云场景中的用例开始，介绍 CMP 的概念，设置 Docker，以及在 Docker 中运行 ManageIQ 容器。

第七章，*构建容器化混合云*，介绍了容器编排平台的基础知识，Kubernetes 的简介，使用 Juju 部署 Kubernetes，并以使用 kubefed 项目基于 Kubernetes 联邦混合云结束。

第八章，*使用预构建混合云解决方案*，介绍了不同提供商提供的各种产品，包括 AzureStack 和 Project Omni。

第九章，*混合云中的 DevOps*，处理传统的开发周期和涉及的步骤，以及 DevOps 和无操作的概念。我们探讨了 IaaC、模板化和配置管理系统及其在开发周期中的作用。我们以 Terraform 及其与示例的部署为例，以巩固 IaaC 的概念。此外，部署 Ansible 和示例以巩固配置管理的概念。

第十章，*混合云监控*，介绍了监控的基础知识，包括 Prometheus 和 Grafana，以帮助我们监控混合云。

第十一章，*混合云中的安全*，从安全和合规标准的概念开始，然后以 HIPAA 为例，阐明需要使用的最佳实践。

# 为了充分利用本书

虽然简单地阅读本书会将不同的架构和云概念传授给读者，但为了跟上进度，请确保您有以下条件：

+   一个互联网连接来下载软件。

+   一个 Ubuntu 16.04 机器作为管理系统。

+   一个完全运行的 OpenStack 部署或一个 Ubuntu 16.04 机器来运行 DevStack。

+   AWS 用户账户——如果您没有用户账户，请确保您的信用卡准备就绪，以便开设免费账户。（请记住，虽然我们已经尽力使用 AWS 的免费层系统，但如果您在另一个区域创建环境，请确保使用适当的实例大小和 AMI ID）。

# 下载示例代码文件

您可以从[www.packtpub.com](http://www.packtpub.com)的账户下载本书的示例代码文件。如果您在其他地方购买了本书，您可以访问[www.packtpub.com/support](http://www.packtpub.com/support)并注册，以便将文件直接通过电子邮件发送给您。

您可以通过以下步骤下载代码文件：

1.  在[www.packtpub.com](http://www.packtpub.com/support)上登录或注册。

1.  选择支持选项卡。

1.  点击代码下载与勘误。

1.  在搜索框中输入书名，并遵循屏幕上的说明。

下载文件后，请确保您使用最新版本解压缩或提取文件夹：

+   Windows 版的 WinRAR/7-Zip

+   Mac 版的 Zipeg/iZip/UnRarX

+   Linux 版的 7-Zip/PeaZip

该书的代码包也托管在 GitHub 上，网址为[`github.com/PacktPublishing/Hybrid-Cloud-for-Architects`](https://github.com/PacktPublishing/Hybrid-Cloud-for-Architects)。如果代码有更新，它将在现有的 GitHub 仓库中更新。

我们还有其他来自我们丰富的图书和视频目录的代码包，可在**[`github.com/PacktPublishing/`](https://github.com/PacktPublishing/)**上找到。查看它们吧！

# 下载彩色图像

我们还提供了一份包含本书中使用的截图/图表彩色图像的 PDF 文件。您可以从这里下载：[`www.packtpub.com/sites/default/files/downloads/HybridCloudforArchitects_ColorImages.pdf`](https://www.packtpub.com/sites/default/files/downloads/HybridCloudforArchitects_ColorImages.pdf).

# 使用的约定

本书使用了多种文本约定。

`CodeInText`：表示文本中的代码词汇、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入和 Twitter 账号。以下是一个例子：“默认值是 HTTP 的端口 `80`，HTTPS 的端口 `443`。”

代码块是这样设置的：

```
provider "aws" {
 access_key = "<Enter Access Key Here>"
 secret_key = "<Enter Secret Key Here>"
 region = "us-east-1"
}
```

当我们希望您注意代码块中的特定部分时，相关的行或项目会设置为粗体：

```
provider "aws" {
 access_key = "<Enter Access Key Here>"
 secret_key = "<Enter Secret Key Here>"
 region = "us-east-1"
}
```

任何命令行输入或输出都按照以下方式编写：

```
sudo cp terraform /usr/local/bin
```

**粗体**：表示新术语、重要词汇或屏幕上看到的词汇。例如，菜单或对话框中的文字会像这样显示。以下是一个例子：“Gartner 引入了双模 IT 概念，并创造了两个术语，称为 **mode-1** 和 **mode-2** 的开发。”

警告或重要注意事项看起来是这样的。

小贴士和技巧看起来是这样的。

# 联系我们

我们欢迎读者的反馈。

**一般反馈**：请通过 `feedback@packtpub.com` 发送电子邮件，并在邮件主题中提及书名。如果您对本书的任何方面有疑问，请通过 `questions@packtpub.com` 发送电子邮件给我们。

**勘误**：尽管我们已经尽一切努力确保内容的准确性，但错误仍然可能发生。如果您在这本书中发现了错误，我们将不胜感激，如果您能向我们报告这一点。请访问 [www.packtpub.com/submit-errata](http://www.packtpub.com/submit-errata)，选择您的书籍，点击勘误提交表单链接，并输入详细信息。

**盗版**：如果您在互联网上以任何形式发现我们作品的非法副本，如果您能提供位置地址或网站名称，我们将不胜感激。请通过 `copyright@packtpub.com` 联系我们，并提供材料的链接。

**如果您有兴趣成为作者**：如果您在某个主题上具有专业知识，并且您有兴趣撰写或为书籍做出贡献，请访问 [authors.packtpub.com](http://authors.packtpub.com/)。

# 评论

请留下评论。一旦您阅读并使用了这本书，为什么不在您购买它的网站上留下评论呢？潜在读者可以查看并使用您的客观意见来做出购买决定，我们在这里的 Packt 可以了解您对我们产品的看法，我们的作者也可以看到他们对书籍的反馈。谢谢！

如需了解 Packt 的更多信息，请访问 [packtpub.com](https://www.packtpub.com/).
