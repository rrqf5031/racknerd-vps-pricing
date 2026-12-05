# RackNerd 特价套餐怎么选：$15.98/年与$21.99/年差在哪？续费会不会涨？建站、跑 Docker、独服各买哪档（附全套餐价格表）

RackNerd 特价套餐现在有两套价格同时在卖。黑色星期五（黑五）那批 1GB KVM 是 **$15.98/年**，官网常规特价页的 1GB 是 **$21.99/年**，两台机器的配置完全一样：1 核、1GB 内存、20GB SSD、3TB 月流量、1Gbps 端口，续费都按原价。预算优先就盯黑五这批，结算页能下单就下单；黑五款要是已经下架，$21.99/年 那档在同价位年付 VPS 里依然算便宜。

下面把两套价格的五档配置全列出来，再补三件影响决策、但很多文章一带而过的事：今年黑五比去年贵了多少、续费到底怎么算、以及下单之后才会碰上的限制。

> 大多数人：1GB KVM，$15.98/年，建站、跑脚本、学 Linux 够用。
> 要跑 Docker 或几个服务：2.5GB，$27.98/年，2 核、6TB 流量。
> 只放网站不想碰系统：虚拟主机 35GB，$9.49/年，达拉斯单机房，最多绑 5 个域名。
> 要整台机器：独服 $64/月起，月付，装机最多 2–3 天。

👉 [先看黑五 1GB 款现在还能不能下单](https://my.racknerd.com/aff.php?aff=22782&pid=968)

## 黑五 VPS 五档：$15.98 到 $94.98，全部年付

五款都是 KVM 架构，1Gbps 端口，1 个独立 IPv4，给完整 root，带 ctrl 面板。机房在下单时选，页面只写「Deploy in Multiple Locations」，没列具体名单。

| 套餐 | 配置（CPU / 内存 / SSD / 月流量） | 价格 | 周期 | 购买 |
| --- | --- | --- | --- | --- |
| 1 GB KVM VPS | 1 核 / 1 GB / 20 GB / 3 TB | $15.98 | 年付 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=968) |
| 2.5 GB KVM VPS | 2 核 / 2.5 GB / 30 GB / 6 TB | $27.98 | 年付 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=969) |
| 4 GB KVM VPS | 4 核 / 4 GB / 60 GB / 10 TB | $47.98 | 年付 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=970) |
| 6 GB KVM VPS | 6 核 / 6 GB / 85 GB / 15 TB | $74.98 | 年付 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=971) |
| 8 GB KVM VPS | 6 核 / 8 GB / 140 GB / 20 TB | $94.98 | 年付 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=972) |

4GB 那款页面标了「Most popular」。每款送一个 Clientexec 授权，官方说品牌版单独买是 $16.95/月，需要就下单后开工单申请。VPS 付款后自动开通，30 分钟内没收到服务信息，先翻一下邮箱垃圾箱再联系客服。

## 常规特价五档：$21.99 起，配置和黑五款不是一回事

这是官网特价页长期挂着的年付 KVM 套餐，同样 1Gbps、1 个 IPv4、完整 root、ctrl 面板。

| 套餐 | 配置（CPU / 内存 / SSD / 月流量） | 年付价 | 购买 |
| --- | --- | --- | --- |
| 1 GB KVM VPS | 1 核 / 1 GB / 20 GB / 3 TB | $21.99 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=952) |
| 2 GB KVM VPS | 2 核 / 2 GB / 35 GB / 5 TB | $35.99 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=953) |
| 4 GB KVM VPS | 3 核 / 4 GB / 60 GB / 7 TB | $59.99 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=954) |
| 6 GB KVM VPS | 6 核 / 6 GB / 100 GB / 12 TB | $89.99 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=955) |
| 8 GB KVM VPS | 7 核 / 8 GB / 150 GB / 20 TB | $119.99 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=956) |

两套价格按内存档位对一遍，结论比「黑五更便宜」这句话具体得多：

- 1GB：配置完全相同，黑五便宜 $6.01。
- 2.5GB 黑五款 $27.98，对比常规 2GB 款 $35.99，便宜 $8.01，内存多 0.5GB、流量多 1TB，硬盘少 5GB。
- 4GB：黑五便宜 $12.01，还多 1 核、多 3TB 流量，硬盘同为 60GB。
- 6GB：黑五便宜 $15.01，流量多 3TB，硬盘少 15GB。
- 8GB：黑五便宜 $25.01，少 1 核、少 10GB 硬盘，流量持平。

也就是说，黑五这批在每一档都比常规特价便宜，多数档位 CPU 或流量还更高，代价基本落在硬盘容量上。目前黑五能不能下单，以结算页为准。

👉 [查看常规特价 1GB $21.99/年 的当前价格](https://my.racknerd.com/aff.php?aff=22782&pid=952)

## 今年黑五比去年贵了多少

这是今年最该知道、却最少被提及的一组数字。五档全部涨价，越往上差价越大。

| 档位 | 2025 黑五 | 2026 黑五 | 差价 |
| --- | --- | --- | --- |
| 1GB | 1 核 / 25GB / 2TB，$10.60/年 | 1 核 / 20GB / 3TB，$15.98/年 | 贵 $5.38 |
| 2.5GB | 2 核 / 45GB / 3TB，$18.66/年 | 2 核 / 30GB / 6TB，$27.98/年 | 贵 $9.32 |
| 4GB | 3 核 / 65GB / 6.5TB，$29.98/年 | 4 核 / 60GB / 10TB，$47.98/年 | 贵 $18.00 |
| 6GB | 5 核 / 100GB / 10TB，$44.98/年 | 6 核 / 85GB / 15TB，$74.98/年 | 贵 $30.00 |
| 8GB | 6 核 / 150GB / 20TB，$62.49/年 | 6 核 / 140GB / 20TB，$94.98/年 | 贵 $32.49 |

配置有升有降：1GB 到 6GB 四档月流量都比去年多，4GB、6GB 各多 1 核；硬盘五档全部缩水，2.5GB 档少了 15GB，8GB 档少 10GB。官方对涨价的解释只有一句「今年硬件紧缺」。

同一条通知里还说了今年不计划做任何黑五闪购，这批套餐就是今年的最低价，库存紧。去年黑五当晚有闪购，今年没有，不用熬夜等第二波。今年也没发过双十一款。

## 虚拟主机、分销主机、独立服务器

**虚拟主机**全部在达拉斯，AdminBolt 面板，带 LiteSpeed、Softaculous、CloudLinux、免费 SSL、免费迁移，JetBackup 每日备份保留 30 天，年付。

| 套餐 | 域名 / 硬盘 / 月流量 | 年付价 | 购买 |
| --- | --- | --- | --- |
| Shared 35 GB | 5 个 / 35 GB SSD / 5 TB | $9.49 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=977) |
| Shared 90 GB | 不限 / 90 GB SSD / 15 TB | $21.99 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=978) |
| Shared 200 GB | 不限 / 200 GB SSD / 40 TB | $49.88 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=979) |

每个账户的 CloudLinux 资源上限是 1 核的 100% CPU、2 GB 内存、80 MB/s 磁盘读写、200 个入口进程。这个额度跑 WordPress 够，跑占资源的插件或采集程序会顶到上限。

**分销主机**同样在达拉斯、AdminBolt 面板，可以贴自己的品牌和白标域名服务器，送免费 Clientexec 授权做客户账单。

| 套餐 | 可开账户 | 硬盘 / 月流量 | 年付价 | 购买 |
| --- | --- | --- | --- | --- |
| Reseller 80 GB | 15 个 | 80 GB SSD / 5 TB | $29.88 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=980) |
| Reseller 115 GB | 25 个 | 115 GB SSD / 20 TB | $54.88 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=981) |
| Reseller 185 GB | 50 个 | 185 GB SSD / 30 TB | $84.88 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=982) |

每个下级账户的资源上限和虚拟主机一样。

**独立服务器**月付，五款都含 /29 段 5 个 IPv4，按单装机，开通最多 2–3 天。

| 处理器（机房） | 内存 | 硬盘 | 流量 / 带宽 | 月付 | 购买 |
| --- | --- | --- | --- | --- | --- |
| Intel Xeon E3-1230 V2（美国，按库存分配） | 16 GB | 256 GB SSD | 30 TB @ 1Gbps | $64 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=973) |
| Dual Xeon L5520（西雅图） | 48 GB | 1 TB SATA | 30 TB @ 1Gbps | $75 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=974) |
| Dual Xeon E5-2660（西雅图） | 64 GB | 1 TB SSD | 不限流量 @ 1Gbps | $139 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=975) |
| Dual Xeon E5-2683 V4（西雅图） | 128 GB | 2 TB SSD | 不限流量 @ 1Gbps | $199 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=976) |
| AMD EPYC 7502P（法兰克福） | 256 GB | 2 × 3.84 TB NVMe | 100 TB @ 10Gbps | $349 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=983) |

E3-1230 V2 那款按库存分到美国有空位的机房，对机房有要求的话，下单前先联系销售确认。

## Windows VPS 和高性能 Linux VPS

这两条产品线在特价页另有入口，硬件比年付特价那批新：AMD Ryzen、DDR5 内存、NVMe 硬盘。

**Windows VPS** 在洛杉矶机房，1Gbps，带授权版 Windows Server 2012/2016/2022，月付。

| 内存 | CPU / NVMe | 月流量 | 月付 | 购买 |
| --- | --- | --- | --- | --- |
| 2 GB | 1 核 / 35 GB | 2 TB | $27.59 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=293) |
| 4 GB | 2 核 / 60 GB | 2 TB | $30.59 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=294) |
| 6 GB | 2 核 / 85 GB | 3 TB | $35.59 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=295) |
| 8 GB | 3 核 / 110 GB | 5 TB | $44.59 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=296) |
| 12 GB | 4 核 / 160 GB | 6 TB | $64.59 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=297) |
| 16 GB | 6 核 / 200 GB | 10 TB | $89.59 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=298) |

**高性能 Linux VPS** 同为 Ryzen + DDR5 + NVMe，多机房可选，但标价周期不统一：512M 那档标的是年付，其余档标的是月付。在这张表里挑之前，先在配置页看清账期，别拿年付价去算月付档，也别反过来。

| 内存 | CPU / NVMe | 月流量 | 标价 | 购买 |
| --- | --- | --- | --- | --- |
| 512 MB | 1 核 / 10 GB | 500 GB | $26.99/年 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=500) |
| 1 GB | 1 核 / 15 GB | 1 TB | $17.99/月 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=501) |
| 2 GB | 2 核 / 20 GB | 2 TB | $20.59/月 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=502) |
| 4 GB | 2 核 / 30 GB | 3 TB | $24.59/月 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=503) |
| 6 GB | 3 核 / 45 GB | 4 TB | $27.59/月 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=504) |
| 8 GB | 3 核 / 75 GB | 5 TB | $36.59/月 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=505) |
| 12 GB | 4 核 / 90 GB | 6 TB | $55.99/月 | [购买](https://my.racknerd.com/aff.php?aff=22782&pid=506) |

年付十几美元和月付十几美元不是同一个量级的支出。要长期跑东西，年付特价那批的单价低得多；要短期试 Ryzen 性能，月付档的折旧压力小。

## 续费、退款，以及第一年之后要花多少钱

VPS 特价续费不涨价，官方特价页的 FAQ 原话是：

> Yes. These RackNerd VPS specials are lifetime recurring. You can renew at the same rate for as long as you decide to keep the service.

翻译过来就是终身循环价，只要不停用，每年按购买时的价格续。这条只覆盖 VPS 特价。虚拟主机、分销主机、独服三个部分没读到续费价格的说明，别把 VPS 的规则套到它们身上。

账期方面，常规 2GB 那档的配置页只有两个选项：$35.99 一年、$71.98 两年。两年价正好是年付的两倍，没有月付项。首页那句「VPS from $2.24/mo」是宣传口径，和年付特价表不是同一套算法，别拿它反推某档有月付。按 1GB 款 $15.98 算，第一年 $15.98，第二年、第三年还是 $15.98，这是官方 FAQ 的口径，不是账单实测。

退款要看条款，不要想当然。服务条款第 3 节写的是默认收款后不提供退款，有申请按个案处理，预付的账户余额明确不可退。取消服务需要在续费日前 5 天通过客户区提交书面通知，合同类服务是 7 天，并可能有提前终止费用。把它当成「几天内无条件退」的人，最后多半要不回来。

👉 [打开结账页核对价格与条款原文](https://my.racknerd.com/aff.php?aff=22782)

## 下单前值得先弄清楚的六个限制

1. **黑五页面没有结束日期。** 首屏那个倒计时是页面脚本每 20 分钟循环一轮，不代表真实截止时间。能不能买，只看结算页还能不能下单。
2. **VPS 是非托管的。** 官方负责硬件、供电、网络和基础设施可用性，系统、软件、防火墙、备份、安全都归你。VPS 默认不含托管备份，重要数据自己安排异地备份。
3. **一键应用会清空现有系统。** ctrl 面板里有 AdminBolt、n8n、Ollama、LibreChat、Portainer、Coolify、CyberPanel、CloudPanel、WireGuard 等一键安装项，执行后会永久清除机器上已有的系统、应用和文件。配置门槛也写明了：OpenClaw 至少 8 GB 内存，Hermes Agent、AnythingLLM、Ollama、LibreChat 至少 4 GB，n8n 或 Coolify 从 2 GB 起比较合适。买 1GB 款装这些，内存先不够。
4. **加配价格没写计费周期。** 以 2GB 档配置页为例，内存在 2GB 之外可加到 3GB（$15.00）或 4GB（$30.00），CPU 在 2 核之外可加到 3 核（$9.00）、4 核（$18.00）、6 核（$36.00）。页面没写这些钱是按年收还是一次性收，结算前自己看清楚，别按年费去估总成本。
5. **机房名单页面不列全。** 黑五页只写多机房可选、下单时选。常规 2GB 配置页上核对到四个选项：New York、Los Angeles DC03、Dallas, TX、Seattle，每个选项带官方 Test IP 标签，可以先 ping 一下再决定。其他四档没逐一核对，不能把这四地当成全部特价档的完整清单。官网「数据中心」页列的 20 个全球机房是站点总表，不等于购物车里能选。
6. **系统镜像和条款各有一条容易忽略的。** 配置页下拉里能看到 Ubuntu 24.04/22.04/20.04/18.04（含一个预装 Docker 的 18.04）、Debian 13/12/11/10、AlmaLinux 8/9、Rocky Linux 8/9、CentOS Stream 9，默认 Ubuntu 24.04；FAQ 提到 Fedora，下拉里没有，自定义 ISO 可以开工单。条款方面，KVM VPS 上不允许做嵌套虚拟化或转卖 VPS（需书面批准），Docker、Kubernetes 这类容器负载不在禁止范围，但要守公平使用条款。

付款方式顺带说一句：结账页支持信用卡、PayPal、支付宝和加密货币，多个渠道都提到过，官方黑五页面本身没列，以你走到付款那一步看到的选项为准。

## 按用途选：五种需求，五档配置

- **建站、跑脚本、学 Linux**：1GB 款 $15.98/年。3TB 月流量对个人站绰绰有余，比常规款省 $6.01，配置一样。
- **跑 Docker、同时放几个服务**：2.5GB 款 $27.98/年，2 核 6TB。内存吃紧就上 4GB 款 $47.98/年，4 核 10TB。
- **只放网站、不想管系统**：虚拟主机 35GB 款 $9.49/年。省掉系统维护，代价是只有达拉斯一个机房、最多绑 5 个域名、CPU 只有 1 核的 100%。
- **要卖主机给客户**：分销 80GB 款 $29.88/年，可开 15 个账户，白标加免费 Clientexec。
- **要整台物理机**：独服 $64/月起。先确认机房和 2–3 天的装机时间能不能接受。

👉 [按 $27.98/年 开通 2.5GB 款跑 Docker](https://my.racknerd.com/aff.php?aff=22782&pid=969)

只需要一台能 SSH 进去、放个静态站或挂脚本的机器，1GB 款 $15.98/年 就够，再往上多花的钱换不到你用得到的东西。4GB 那档标着 Most popular，但多数个人用途碰不到 4 核 10TB 流量。

下单前确认两件事：结算页上黑五款还能不能选，以及你要的机房在不在下拉里。前者决定你花 $15.98 还是 $21.99，后者决定这台机器放上去之后的访问速度。

👉 [去结账页看当前在售套餐和可选机房](https://my.racknerd.com/aff.php?aff=22782)
