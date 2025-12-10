# 第九章：监控混合云

如果你曾经运行过，或者在一个 IT 运营环境中工作过，你将同意我说的一个关键运营方面是监控和主动而不是被动。

然而，在混合云世界中，这种监控变得极其重要。原因在于我们开始将基础设施视为*牛群*，大多数时候，我们甚至不尝试并解决这些问题，而是*撕毁并替换*基础设施。其中一些实际上是自动的。例如，如果一个托管应用程序的 Kubernetes pod 因底层基础设施而关闭，系统将简单地在其位置生成一个新的，所有这些监控都是必不可少的。

由于你在阅读这本书，我认为可以安全地假设你正在计划或实施混合云环境的创建/优化或运营。在这方面，你会欣赏到，为了达到自我修复的应用，监控起着关键作用。

# 监控中的传统概念

**监控**是一个已经以许多不同的方式解决了许多不同层次的问题。让我们看看监控的不同人群：

+   可用性监控（开启/关闭监控）

+   性能监控（时间序列—CPU、内存、利用率等）

在基础设施方面，可用性监控和性能监控都得到应用，但应用方面在性能监控上稍微重一些，因为应用的可访问性本身就在基础设施级别由负载均衡器等监控。

以下图表显示了不同类型的监控系统中通常使用的不同协议：

![](img/94d9a6d1-add3-4357-9243-a8b9aa57620a.png)

# 可用性监控

这是最简单的监控类型，将正在监控的对象标记为*开启*或*关闭*。这通常使用几种协议，如 ICMP (`ICMP_ECHO`)，有时甚至使用 TCP 和 UDP（或对这些协议的增强验证）。

在大多数情况下，这是通过*轮询*方法完成的，这意味着监控系统向被监控的服务器发送探测器。如果探测器失败几次，系统就会被标记为已关闭。可用性监控是无代理的，依赖于默认运行的网络堆栈。

理想情况下，轮询机制包含以下设置：

+   **轮询间隔**: 这是发送探测器的间隔

+   **超时**: 这是自上次成功响应以来考虑系统是否已关闭的时间

这部分监控也可以通过 SNMP 协议的陷阱功能完成，我们不需要持续轮询，但如果发生事件，设备会让我们知道它正在使用 SNMP 陷阱功能。虽然这种机制可用，但许多系统管理员并不使用并依赖这一功能。

下面的截图来自工具 OpenNMS，显示了可用性监控事件，展示了我们正在讨论的监控类型：

![图片](img/cde578cb-e10a-40d0-a1e4-a7a9e6be311e.jpg)

在理解了可用性监控的本质之后，让我们看看它是如何进行的。

# ICMP 监控

这仅仅意味着发送一个 ICMP 回显数据包，也称为**网络 ping**，并在预定义的时间内等待响应。该数据包是无状态的，可以穿过防火墙。然而，一些防火墙出于安全考虑决定阻止它，但 ICMP 几乎总是可以在数据中心内部使用。这些数据包处理起来（相对而言）并不复杂，因此不会对服务器造成很大负载。

在过去，有一种攻击方式，数千个 ICMP 请求会涌入系统的内存，从而阻止了可信请求，并造成拒绝服务攻击。这种 ping 被称为**死亡 ping**。

虽然大多数设备对这种攻击具有免疫力，但至今为止，为了防止这种攻击和防止**指纹识别**——在攻击之前获取有关网络资产的信息，外部网络（在可能的情况下）不允许使用 ICMP。

对 ICMP 的响应仅仅意味着被监控的**节点**中的网络堆栈正在运行，无法推断出正在运行的应用程序的信息。

# TCP/UDP 监控

TCP/UDP 监控比我们在上一节中看到的简单 ICMP 回显要复杂一些。在这里，向网络堆栈上的一个端口发送一个连接，并检查该端口是否打开。

网络端口不过是与网络堆栈中的一个数字相关联的**内存缓冲区**。一旦应用程序需要监听网络流量，它就会调用操作系统内核，请求一个数字和一个内存位置。

内核分配数字和内存位置，并让 TCP/IP 堆栈了解这一点。一旦有人向该端口发送数据包，TCP/IP 堆栈通过各个层穿越，将**段**放在内存位置上。

然后，读取内存位置并清除它的责任就落在了应用程序身上。因此，如果应用程序不存在，端口将不会打开并监听。

下图以简化的方式展示了从打开端口到在其中存储数据的过程：

![图片](img/2e98e141-d3fe-4beb-bc77-e79cb6a2a852.png)

检查一个已打开的**端口**可以确认服务器上是否运行了某个应用程序。例如，如果 TCP 端口`80`已打开，那么很可能是该节点上运行了 Web 服务器。这比仅仅检查网络堆栈是否运行要好一些。

如你所知，TCP 健康检查大约需要三个数据包来通过几个标志建立连接。（TCP 超出了本书的范围，因此没有详细说明。）

在建立 TCP 连接时，我们发送的第一个数据包是否设置了 SYN（同步）标志，这被称为 SYN 数据包。然后服务器通过发送自己的 SYN 并确认我们的 SYN（SYN-ACK 数据包）来响应，最后，我们确认服务器的 SYN（ACK 数据包）。这个过程还初始化了序列号、窗口大小等。

为了监控一个端口，我们可以简单地通过向我们要监控的 TCP 端口上的节点发送一个 SYN 数据包来建立连接。如果我们收到 SYN-ACK 响应，那么该端口正在监听。

优点是这种监控可以从外部防火墙进行，因为我们试图模拟一个真实世界的例子，这意味着尝试连接到我们 Web 服务器的客户将不得不这样做。

TCP 监控可以通过以下两种方式之一进行：

+   **TCP 半开连接**：在这种情况下，我们发送 SYN 数据包。当收到 SYN-ACK 响应时，我们简单地不进行响应。在这种情况下，服务器会保持连接开放一段时间，等待我们的 ACK 数据包。

+   **TCP 全开连接**：在这种情况下，当收到 SYN-ACK 数据包时，我们通过发送一个**终结**（**FIN**）或**重置**（**RST**）来响应，告诉服务器终止连接。

在发送 RST 标志后，TCP 全开连接比半开连接更适合被监控的节点，因为节点会释放为连接分配的内存。

TCP 半开连接对于监控服务器来说更好，因为它不需要发送另一个数据包，可以直接监控其他服务器。

# 增强型监控

与 ICMP 监控相比，TCP 和 UDP 监控更进一步；然而，如果应用程序“挂起”，TCP 端口可能处于开启状态，但应用程序没有从内存缓冲区中获取数据。

为了验证应用程序本身可能正在运行，我们使用增强型监控，其中要求应用程序执行某个特定任务，然后检查响应以查看是否一切匹配，然后被认为是上线或下线。

例如，假设我们正在监控网络服务器，并创建了一个名为 `testmonitor.html` 的页面，其内容为 `Webserver is UP`。增强型监控将执行一个 HTTP GET 请求以获取页面，并可以验证内容。

增强型验证主要用于负载均衡器，以确保节点绝对在线并按预期提供服务。

# 基于 SNMP 的可用性监控

可用性监控也可以使用 SNMP 进行；然而，当涉及 SNMP 时，我们不仅进行可用性监控，因此这一点将在下一节中介绍。

总结来说，可用性监控是一个事件（是上线还是下线），并在多个地方使用，例如在负载均衡器监控中标记服务器上线或下线，以及在一般操作中在 ITSM 工具中创建一个工单，这允许操作团队对事件做出反应。

# 性能监控

性能监控在轮询模型中也会进行，但通常需要一个代理。这可能是一个标准的 SNMP 代理或监控服务器代理。在基础设施层面，性能监控是为了获取关于 CPU、内存、网络利用率等信息，在应用方面，一些参数，如堆大小和连接数，也是关注的重点。

请记住，协议本身并不创建图表，但接收信息的监控系统将它们内部存储在时间序列数据库中，并在阈值被突破时触发警报。

以下是从 Cacti 开源产品中提取的仪表板，展示了 CPU 利用率监控：

![图片](img/510b236a-b593-44f8-b324-b926db3e7f72.png)

在大多数情况下，这些系统的指标通常使用 SNMP 和 WMI（在 Windows 的情况下）提取，一些工具制造商可以编写自己的代理，这些代理可以在操作系统内部运行。

# SNMP 监控

**简单网络管理协议** (**SNMP**) 是一种广泛使用的协议，用于在客户端-服务器环境中检索指标。

正在被监控的节点通常安装了**SNMP 代理**。它们通常监听 UDP 端口`161`。然后 SNMP 服务器可以对这些节点发出请求以获取某些信息。

所请求的信息被编码在一系列称为**对象标识符** (**OID**) 的数字中。OID 以树状结构组织，以实现可扩展性和易于使用。由于 OID 是树状结构，它也可以像树一样遍历，这意味着您可以请求某个分支下的所有条目，转到下一个条目，转到上一个条目，等等。要查看 OID 树，请访问：[`www.oid-info.com/cgi-bin/display?tree=0`](http://www.oid-info.com/cgi-bin/display?tree=0)。

树状结构允许制造商添加新的分支，以便添加有关其产品的信息。例如，某个打印机制造商决定公开打印机的墨水/碳粉水平；他们可以在其分支中添加 OID。标准系统的 OID 也已定义。

例如，主机名、描述等 OID 已经定义，因此制造商可以简单地使用这些。以下是一些示例 OID 及其相应的树状结构（它们都属于同一分支）：

+   `1.3.6.1.2.1.1.1`: `sysDescr`

+   `1.3.6.1.2.1.1.2`: `sysObjectID`

+   `1.3.6.1.2.1.1.3`: `sysUpTime`

+   `1.3.6.1.2.1.1.4`: `sysContact`

+   `1.3.6.1.2.1.1.5`: `sysName`

+   `1.3.6.1.2.1.1.6`: `sysLocation`

+   `1.3.6.1.2.1.1.7`: `sysServices`

![图片](img/e8cc9dc3-289b-4ef6-a428-1175ab23ec65.png)

SNMP 协议有三个版本，大多数人使用版本 2 或 3 来进行调用。虽然 SNMP 版本 3 由于加密等原因更安全，但 SNMP v2c 在大多数时候仍然占据主导地位。

SNMP 还允许节点直接向 SNMP 捕获接收器发送 SNMP 捕获或事件。以下图示显示了 SNMP 轮询和捕获的概念操作：

![图片](img/7c8560e8-9f79-481b-85dc-1544493d5f27.png)

如我们明显看到的，这种方法使我们能够比可用性监控允许我们做的更深入地了解服务器。

# WMI 监控和自定义代理监控

**Windows 管理规范**（**WMI**）用于单独监控 Windows Server。虽然没有理由不能使用 SNMP，但微软引入了 WMI 以原生方式与多个操作系统一起工作。它使用 RPC 进行通信，但基本思想和概念保持不变。

几个监控系统可以使用它们自己的自定义代理进行监控。虽然概念变化不大，但它们可以执行以下操作：

+   使代理足够智能，以便将数据发送到监控服务器，而不是让监控服务器轮询数据。这有助于监控服务器变得更加基于事件。

+   添加一些代码，执行某种特定的监控。例如，可以教会代理提供关于运行应用程序的深入见解——例如堆内存、变量锁定等。大多数应用程序监控系统都使用这种模式。

# 监控混合云

带着关于监控的知识，让我们看看在混合云世界或仅仅是云世界中，这种变化是如何发生的。我们是否可以使用在传统环境中使用的相同系统来监控新的系统？

答案是*是的*，对于它被设计用于监控的系统，我们可以。这意味着在本地或云上监控虚拟机或物理机之间没有区别；我们可以使用相同的机制。

然而，这是否推荐？答案是，实际上并不推荐。如果你问为什么，让我们看看背后的主要原因，如下列所示：

+   云平台已经监控了一些资源（为了自动扩展等）；旧监控系统不支持这些

+   正在使用一些新的服务，而旧系统不知道如何监控这些系统（例如容器）

+   新的工具已经进行了一些改进，以实现更优化的效果，因此如果我们以相同的方式进行监控，我们将失去这些功能

但是，那么问题来了，新的监控系统是否与之前的系统完全不同地做事情？对这个问题的答案是*不*。

新时代的监控系统做的是旧系统曾经做的事情（也许更好一些）；然而，关键的区别是，新的系统了解底层平台，并且可以从那里获取指标。在云的情况下，它们可以从云提供商那里获取指标，而在容器的情况下，它们可以从容器主机那里获取指标。

监控的另一个方面是超越了传统监控的概念，即使用 Splunk、ELK Stack 和 Graylog 等产品进行的**日志监控**。

以最简单的方式解释日志监控，就是将多种设备的日志存储在同一个可搜索的位置。这有助于关联日志并从中获取洞察。这些信息也被输入到多个分析引擎中，以诊断，甚至在某种程度上预测基础设施和应用程序的故障/问题。

有许多新的监控解决方案，但正如我们在整本书中所做的那样，我们将查看新一代监控系统中最好的开源产品。

# Prometheus

**Prometheus** ([`prometheus.io`](https://prometheus.io)) 是新一代开源监控系统中最好的系统之一。该系统在众多特性中拥有最好的时序数据库。此工具支持多种云后端，并支持维度数据模型。

在核心上，Prometheus 系统抓取 HTTP 端点并获取指标。然后将其存储在其自己的时序数据库中。该工具本身不提供仪表板，因此我们还将使用 Grafana 来提供所需的仪表板。它还使用一个独立的警报管理器来生成事件，以防阈值被突破。这个系统一起被称为 **Grafana-Alertmanager-Prometheus**（**GAP**），在云场景中被广泛使用。

# Prometheus 的实现架构

让我们看看系统的实现方式和如何将其设置为一个监控解决方案。Prometheus 系统可以与 HTTP 端点通信，因此概念架构如下：

![](img/3084d084-0411-4e5d-9092-eab199db9f7f.png)

观察包括 Grafana 和 Alertmanager 的整体架构，架构看起来如下所示，该图来自官方 Prometheus GitHub 页面 ([`github.com/prometheus/prometheus`](https://github.com/prometheus/prometheus))：

![](img/f0ff68f2-209c-4189-a1f4-ffcb1ece178c.png)

导出器类似于 Prometheus 的代理，因为它们成为 Prometheus 抓取指标的 HTTP 端点。这些还使 Prometheus 非常可扩展、健壮和无状态。

导出器本身编写起来相当简单，因此可以添加任何所需的导出器。导出器可以用多种语言编写。有关 Prometheus 仪表化的详细信息，请参阅：[`prometheus.io/docs/instrumenting/clientlibs`](https://prometheus.io/docs/instrumenting/clientlibs/).

可用的导出器列表请参阅：[`prometheus.io/docs/instrumenting/exporters/`](https://prometheus.io/docs/instrumenting/exporters/).

# 安装 Prometheus

系统安装有几种选项，从直接使用二进制文件安装到使用 Docker 容器，以及别忘了从源代码安装。有关所有可用选项的链接，请参阅以下链接 [`prometheus.io/docs/prometheus/latest/installation/`](https://prometheus.io/docs/prometheus/latest/installation/)。

我们将把它安装在我们正在运行的管理服务器上（与运行 Juju、Terraform 和 Ansible 相同的地方）。然后我们将安装节点和 AWS 导出器。

安装过程使用以下步骤完成：

1.  从下载页面下载可执行文件

1.  解压并将可执行文件移动到适当的路径

1.  创建目录

1.  为 Prometheus 创建 systemd 服务

# 下载 Prometheus

前往[`prometheus.io/download`](https://prometheus.io/download)下载页面，获取你分布版本的下载链接。由于我们使用 Linux，我们将使用 Linux 版本（在本书编写时，版本为 2.1）：

```
wget https://github.com/prometheus/prometheus/releases/download/v2.1.0/prometheus-2.1.0.linux-amd64.tar.gz
```

下载完成后，让我们解压并解压缩它。这将给我们一个包含两个子目录和两个可执行文件的文件夹：

```
tar -xvzf prometheus-2.1.0.linux-amd64.tar.gz 
```

# 设置目录

我们现在将创建相关的目录、用户，并移动文件：

```
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
sudo useradd prometheus

# Moving the executables
sudo cp prometheus-2.1.0.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-2.1.0.linux-amd64/promtool /usr/local/bin/

#Copying the folders 
sudo cp -r prometheus-2.1.0.linux-amd64/consoles /etc/prometheus
sudo cp -r prometheus-2.1.0.linux-amd64/console_libraries /etc/prometheus

#Modifying the permissions
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus/
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
```

# 设置启动脚本

一旦完成，Prometheus 在技术上已经安装并准备好启动。然而，我们将创建一个 systemd 文件来启动和停止 Prometheus 服务，这样我们就可以使用`systemctl`命令：

```
sudo su 

cat <<EOF >> /etc/systemd/system/prometheus.service
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
 --config.file /etc/prometheus/prometheus.yml \
 --storage.tsdb.path /var/lib/prometheus/ \
 --web.console.templates=/etc/prometheus/consoles \
 --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
EOF

exit
```

之前的代码只是简单地提到 Prometheus 配置文件将位于`/etc/prometheus/prometheus.yml`，时间序列数据库将存储在`/var/lib/prometheus/`。

系统仍然不会启动，因为我们还没有创建一个配置文件来工作。

# 设置节点导出器

此步骤是可选的，但将为你提供关于导出器概念的一些见解。在这里，我们将安装一个节点导出器，这将帮助 Prometheus 通过当前运行的节点进行抓取。

步骤与安装 Prometheus 系统类似：

1.  下载

1.  创建目录和用户

1.  启动脚本

为了简洁起见，我们只需查看以下命令：

```
cd ~ 
wget https://github.com/prometheus/node_exporter/releases/download/v0.15.2/node_exporter-0.15.2.linux-amd64.tar.gz
```

下载完成后，执行以下命令：

```
tar -xvzf node_exporter-0.15.2.linux-amd64
sudo sudo useradd node_exporter
sudo cp node_exporter-0.15.2.linux-amd64/node_exporter /usr/local/bin
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter

sudo su 

cat <<EOF >> /etc/systemd/system/node_exporter.service
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]

User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target

EOF #Lets exit the root mode exit
```

如前所示，完成节点导出器启动配置后，我们可以使用以下命令启动它：

```
sudo systemctl start node_exporter 
```

我们可以看到`node_exporter`正在运行，默认监听端口`9100`（通过输入`sudo netstat -lnp | grep node_exporter`命令进行验证）。

现在，节点导出器正在通过 HTTP 协议导出所有指标。你可以通过访问：`http://[你的机器的 IP 地址]:9100/metrics`来查看。

例如，我正在简单地使用以下命令从节点（本地）查找 CPU 指标：

```
curl http://localhost:9100/metrics 2>/dev/null | grep -v "#" | grep cpu 
```

如果你注意到，与 SNMP 协议中找到的相同指标（注意上一节中 Cacti 的截图），但通过 HTTP。

# 配置 Prometheus

现在我们已经安装了 Prometheus 并安装了一个节点导出器，我们将配置 Prometheus 使用其配置文件从不同的数据源收集数据。

由于上一节中创建了 systemd 文件，Prometheus 配置将位于 `/etc/prometheus/prometheus.yml`。

此文件包含全局配置以及它需要抓取的每个导出器的配置：

请记住，配置是 YAML 语法，缩进是一个关键方面（类似于 Python）。

```
sudo su

cat <<EOF >> /etc/prometheus/prometheus.yml
global:
 scrape_interval: 15s
scrape_configs:
 - job_name: 'prometheus_scrape_self'
 scrape_interval: 5s
 static_configs:
 - targets: ['localhost:9090']
 - job_name: 'node_exporter_scraper'
 scrape_interval: 5s
 static_configs:
 - targets: ['localhost:9100']

EOF

exit 
```

因此，配置文件的內容告诉 Prometheus 服务器，`global` 配置每 30 秒被抓取一次。然而，我们配置目标每 10 秒抓取一次。我们简单地将目标作为可以找到导出器的 HTTP 端点。由于这两个导出器（本身和 `node_exporter`）都在同一台机器上，所以我们使用了 localhost。

提到的 `job_name` 只是一个标签，所以请提及一些描述性的内容。有关我们可用的所有配置参数的详细信息，请参阅：[`prometheus.io/docs/prometheus/latest/configuration/configuration/`](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)。

一旦配置就绪，我们可以使用以下命令启动 Prometheus：

```
sudo systemctl start prometheus 
```

一旦系统准备就绪，您可以通过导航到 `http:<服务器 IP 地址>:9090` 来查看 Prometheus 正在收集数据：

![图片](img/bf8b2164-07ef-4806-af96-25e2c40d516f.png)

如您所见，我们正在查看 Prometheus 正在抓取并保留在它的 **时间序列数据库**（**TSDB**）中的节点活动内存。Prometheus 执行的图形化非常基础，因此我们将使用 Grafana 来显示仪表板。

# Grafana

**Grafana** ([`grafana.com`](https://grafana.com)) 是一个开源平台，可用于仪表板和数据分析。它支持 Prometheus 作为数据源之一（以及其他许多数据源，如 InfluxDB 和 Graphite）。

# 安装 Grafana

在本节中，我们将快速安装 Grafana 并添加我们的 Prometheus 数据源。安装过程相当直接，我们将在我们的管理盒子上安装它。有关其他操作系统的说明，请遵循此链接：[`docs.grafana.org/installation`](http://docs.grafana.org/installation)。

由于我们使用的是 Ubuntu，说明中包括以下内容：

1.  下载 Debian 软件包

1.  安装 Debian 软件包：

```
wget https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana_4.6.3_amd64.deb \
&& sudo apt-get install -y adduser libfontconfig \
&& sudo dpkg -i grafana_4.6.3_amd64.deb
```

可以从之前提到的下载页面获取 URL。一旦安装完成，我们可以使用以下代码启动服务：

```
sudo service grafana-server start 
```

这将在端口 `3000` 上启动服务器。默认凭据是 `admin`/`admin`：

![图片](img/9bd7fc4c-8f1f-48ae-8267-5f53277672e6.png)

# 配置 Grafana 以使用 Prometheus

一旦安装了 Grafana，点击添加数据源，并提供名称和 URL。由于我们没有启用任何身份验证，请将所有这些留空：

![图片](img/ac1bc62b-63f5-4b6c-8f66-9414b54afc39.png)

一旦添加了数据源，我们将创建一个仪表板。Grafana 已经为 Prometheus 提供了一个默认的仪表板，我们将使用它。导航到 [`grafana.com/dashboards`](https://grafana.com/dashboards) 查看可用的预定义仪表板。我们将使用通用节点仪表板 ([`grafana.com/dashboards/3297`](https://grafana.com/dashboards/3297))。

然后，导航到 首页 | 仪表板 | 导入，并将链接粘贴到对话框中：

![](img/c8003cd7-ae08-449c-a233-4c6843e90019.png)

一旦仪表板准备就绪，您将看到它充满数据：

![](img/6f190087-d7c1-49a7-ac97-6f9409cb9b8a.png)

我们可以在 Grafana 中创建自己的仪表板，有关入门信息可以在： [`docs.grafana.org/guides/getting_started/`](http://docs.grafana.org/guides/getting_started/) 找到。

# 摘要

本章中我们介绍的系统需要一些额外的更改才能使其适用于生产环境，例如使用用户凭据来保护 Prometheus。然而，这个系统是可扩展的，并支持监控云中使用的系统，如 Ceph、HAProxy、OpenStack 以及各种时间序列数据库。

Prometheus 的数据模型和查询语言功能强大，使我们能够以更快的速度执行各种操作。请记住，在前面的章节（处理 Prometheus 和 Grafana）中，我们没有考虑到生成警报的能力。Alertmanager ([`prometheus.io/docs/alerting/alertmanager/`](https://prometheus.io/docs/alerting/alertmanager/)) 可以用于这些目的，并且它支持基于标签的多种通知和静音功能。

我们几乎完成了这本书的编写，在下一章和最后一章中，我们将探讨一些安全最佳实践和一些通常遵循的合规标准。
