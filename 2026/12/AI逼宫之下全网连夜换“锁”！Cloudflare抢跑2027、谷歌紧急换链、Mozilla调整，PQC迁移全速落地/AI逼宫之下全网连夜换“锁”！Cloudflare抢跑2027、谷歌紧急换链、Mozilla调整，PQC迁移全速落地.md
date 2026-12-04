---
title: AI逼宫之下全网连夜换“锁”！Cloudflare抢跑2027、谷歌紧急换链、Mozilla调整，PQC迁移全速落地
date: 2026-12-04
source: https://mp.weixin.qq.com/s/dvNBvGRlDC2hu_1BlGD0MA
images: 11
---

![](images/e27d77fd.jpg)

公钥密码开放社区

  

Cloudflare CEO 紧急警告，

改写「后量子」到「后 AI」？

从 2029 提前到 2027

短短 48 小时，浏览器、云服务商、CA 接连亮牌。整个 WebPKI 生态，正在以一种前所未有的默契加速换“锁”。

  

这两天，密码学圈有点不太平。

  

导火索是 AI 在密码学研究里捅出了新动静，围绕现有加密算法还靠不靠谱的讨论瞬间炸开了锅。紧接着，**美国国家安全局** （NSA）和**英国国家网络安全中心** （NCSC）下场建议加快向**后量子密码** （PQC）迁移；**Amazon** 、**Anthropic** 、**Apple** 、**Cloudflare** 、**Google** 、**Microsoft** 、**OpenAI** 、**Oracle** 这八家几乎掌管着半个互联网和 AI 算力的巨头，更是罕见地凑到一起联合发声，呼吁加速落地 NIST 后量子密码标准。

  

 *相关阅读：*

  * [并非RSA危机，而是PQC算法？Anthropic连发4篇论文，Claude到底发现了什么？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247491927&idx=1&sn=743bfc5553717ca4cdde4be6043559e4&scene=21#wechat_redirect)

  * [密码学大地震！美国白宫、英国NCSC接连回应，OpenAI、Anthropic等科技巨头联合发声！](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247491954&idx=1&sn=2082323cf6c9015d319b752402f4b025&scene=21#wechat_redirect)

  

但真正把气氛推向高潮的，是 Cloudflare CEO Matthew Prince 在社交平台 X 上的一番意味深长的发言：

  

![](images/52d481df.jpg)

  

尤其值得注意的是他最后这句话：

  

**Post-quantum, maybe more appropriately called Post-AI** （后量子，或许更准确地说，是后 AI）。

  

好家伙，原本防的是量子计算机，现在连名字都要被改成“后 AI”了？

  

![](images/9f923236.jpg)

  

虽然“后 AI”并不是什么学术黑话，只是 Matthew Prince 用来形容 AI 正在重写密码安全评估规则的一个比喻，但这话从每天扛着全球海量流量的基础设施掌门人嘴里说出来，已经够让人浮想联翩了。

  

这还没完，随后他又补了一刀：目前**最好的建议就是听 NSA 的，尽快迁移算法** 。他特意安抚说，天还没塌，研究人员都在负责任地推进，距离真正的攻击手段落地也还有窗口期——但话锋一转，他丢下了一句极具分量的判断：**“这件事已经不再是一次演习（This is no longer a drill）。”**  

  

![](images/04bc8614.jpg)

  

从“别低估”到“这不是演练”，安全圈的警报声肉眼可见地拉到了最高档。

  

当然，先别急着慌。截至目前，**没有任何公开证据表明 RSA-2048 或 ECC 已经被破解** ，美国相关机构也出来降温，称近期 AI 的研究进展还没对现有密码体系构成即时、广泛的威胁。

  

但老话说得好，**不要看他们说了什么，要看他们做了什么。**

  

当基础设施巨头们嘴上说着“还有时间”，身体却诚实地集体踩下油门时，这事就绝对不简单。

  

最直接的证据，就是 **Cloudflare** 连夜改了自己的时间表：原定**2029 年** 才完成的全面后量子迁移，硬生生提前到了**2027 年** ，直接砍掉两年缓冲期。

  

![](images/864e2efe.jpg)

  

而且，这还只是多米诺骨牌的第一张：

  

  * 12 月 3 日，全球最大的免费证书颁发机构（CA） **Let’s Encrypt** 宣布加快后量子 TLS 证书准备，瞄准 2027 年 2 月初开放 **MTC 证书** ；

  * 同一天，**Mozilla** 宣布调整 Firefox 的 TLS 密钥交换策略；

  * 北京时间 12 月 4 日早晨，**Google Trust Services** （GTS）紧随其后，甩出了证书链迁移建议。

  

短短 48 小时，浏览器、云服务商、CA 接连亮牌。整个 WebPKI 生态，正在以一种前所未有的默契加速换“锁”。

  

哨声已经吹响，这场全网换“锁”工程，究竟该怎么推进？

  

  

  

01

**从 2029 砍到 2027：**

**Cloudflare 为什么突然踩死油门？**

  

先来看这次最受关注的 Cloudflare。

  

12 月 3 日，Cloudflare 正式公布 **Project Quantum Leap** （量子飞跃计划），直接把全面完成后量子密码迁移的目标时间，从原定的 2029 年硬生生提前到了 2027 年。

  

为什么突然这么急？

  

按 Cloudflare 的说法，过去大家防的是**“未来的量子计算机”** ，算的是十年八年后的远账；但现在，AI 正在疯狂加速密码学研究，直接把时间表压缩了，给整个行业硬生生塞进了一个新的高危变量。

  

结合最新的风险评估，以及 **NSA** 、**ONCD** 和**CISA** 发布的联合声明，Cloudflare 决定直接砍掉两年缓冲期。

  

这里有个极其微妙的细节，藏在官方的措辞里。

  

12 月 2 日，美国这三家安全机构在联合声明中指出，美国企业近期披露的研究发现，确实已经触及了部分在用密码技术的安全边界，但评估认为“尚未构成立即且广泛的威胁”。

  

注意，捅出新动静的，绝不止 Anthropic 一家。

  

NSA 在同日发布的另一份公告里原文写的是"多家，**前沿超级智能企业** （Frontier SI companies）已与美国政府接触、负责任地披露影响部分在用密码系统安全的发现"。虽然官方没点出具体名单，但联系到此前 OpenAI 首席研究官 Mark Chen 曾紧急要求员工“停止用模型跑密码学数学问题”的动作，不难推断：**其他顶级实验室大概率也摸到了门道、交了底，只是秘而不宣罢****了。**

  

翻译成大白话就是：RSA 和 ECC 还没被攻破，天还没塌；但攻防的天平正在加速倾斜，按老黄历评估风险已经不安全了。

  

虽然 Matthew Prince 在 X 上把气氛拉得很满，但具体的研究细节目前仍处于保密状态，我们**不能仅凭只言片语就断定某种算法已经失效** 。

  

真正值得关注的，是 Cloudflare 已经把风险判断转化成了明确的工程时间表。

  

根据 Cloudflare 公布的计划：

  

  * **2026 年底：** 所有关键系统组件支持后量子密码，包括内部 CA。

  * **2027 年第一季度：** 具备签发**后量子 MTC 证书** 的能力。

  * **2027 年第二季度：** 内部及面向客户的接口支持后量子 JWT，以及具备后量子加密和认证能力的 TLS、SSH。

  * **2027 年底：** 所有 Cloudflare 产品及内部基础设施完成后量子迁移。

  

这里面，最值得 PKI 行业关注的，是 2027 年第一季度的 MTC 证书签发能力。

  

因为这意味着，Cloudflare 的后量子迁移不再只停留在 TLS 通信加密层面，而是开始向**网站身份认证** 和**数字证书体系** 延伸。

  

  

  

02

**明年一季度，**

**两份路线图指向同一种证书**

  

为什么 Cloudflare 非要把宝押在 MTC 上？这得从我们每天打开网站时，那几毫秒里发生的 HTTPS 握手说起。

  

每次你访问一个 HTTPS 网站，浏览器和服务器都要先对一次暗号，解决两个核心问题：

  

  * **防偷听（通信加密）** ： 双方如何安全地建立会话密钥，保证路上的数据不被黑客截胡？

  * **防冒充（身份认证）** ：浏览器如何确认，自己连接的确实是目标网站，而不是一个冒充者？

  

前者主要涉及的是密钥交换，后者靠的则是数字证书和整个 PKI 信任体系。

  

Cloudflare 在此次公告中披露，在浏览器发起、连向其网络的连接中，已有 73% 采用后量子密钥协商，但这些连接仍然依靠传统数字证书验证网站身份。

  

技术上可行。IETF 已经发布规范，明确了如何在 X.509 证书中使用**后量子签名算法 ML-DSA** 。实际部署时要考虑的是，ML-DSA 签名比常用的 ECDSA 签名大得多。如果浏览器每次建立新连接，都要接收包含多个较大签名的证书链，TLS 握手需要传输的数据也会随之增加。

  

![](images/76f03e8b.jpg)

  

**MTC 提供了另一种验证方式。** CA 把证书签发信息记录在 Merkle 树中。如果浏览器已经获得了相应的、可信的树状态，服务器就可以提供一份紧凑的证明，让浏览器核验这张证书是否已被收录，从而**减少握手中传输的数据量** 。这是 MTC 对后量子证书尤其有吸引力的原因。目前，这项规范处于 IETF 工作草案阶段。

  

![](images/a9b0524b.jpg)

  

 *相关阅读 ：*

  * [为什么需要MTCs？——为后量子时代的Web PKI寻找最优解](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247491037&idx=1&sn=d72c1789152cab1b8288f6a01ee6674a&scene=21#wechat_redirect)

  * [Google、Apple 加速推进：MTC 在后量子 WebPKI 中走到哪一步了？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247491227&idx=1&sn=e441982c3fb7f5f299408d29a5aaf319&scene=21#wechat_redirect)

  * [实操指南：如何在 Chrome 中配置并运行 MTC 证书测试环境？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247491097&idx=2&sn=958319b77a4ce8222ccfb015de075274&scene=21#wechat_redirect)

  

围绕这项技术，**Cloudflare** 和**Let’s Encrypt** 都把下一步签发目标放在了 2027 年第一季度。

  

先看 Cloudflare。

  

按照其公布的 Project Quantum Leap 路线图，Cloudflare 已经与**Chrome** 完成 MTC 试点，计划在 2027 年第一季度末具备签发后量子 MTC 证书的能力，并计划**在 2027 年初签发首批 MTC 证书** 。

  

值得一提的是，目前咱们国内的头部 CA 机构亚洲诚信TrustAsia 已接入 Chrome MTC 测试生态验证，并率先在全球范围内签发了可信 MTC 测试证书。

  

再看 Let’s Encrypt。

  

12 月 3 日，Let’s Encrypt 宣布加快采用 ML-DSA 的 MTC 签发准备，争取在**2027 年 2 月初** 面向用户开放签发。实际上线时间取决于研发进度，以及与浏览器和根证书计划的协调。

  

对于开发自动化证书申请工具的团队，Let’s Encrypt 提出了三项适配建议：

  

  * **支持 ACME 签发配置（profiles）** ，能够按相应配置申请证书。

  * **支持 ML-DSA** ，将其纳入客户端支持的算法。

  * **支持获取 landmark-relative certificates** ，即能依据特定 Merkle 树状态验证的证书。

  

这意味着，未来即使 CA 开放了 MTC 签发，网站也不一定能够直接使用。

  

今天能够通过 ACME 协议自动申请和续期传统 TLS 证书，并不代表同一套客户端已经能够处理 MTC。**证书申请、自动签发、部署更新以及浏览器验证，都需要完成相应适配** 。

  

一边是掌握海量站点的免费 CA，一边是扛着全球流量的云基础设施巨头。一左一右，时间点严丝合缝。

  

信号已经再明显不过了：

**  
**

**后量子证书正在走出实验室的 PPT，正式进入真刀真枪的实战部署阶****段** 。

  

  

  

03

**Firefox 调整密钥交换偏好**

**GTS 建议客户切换证书链**

  

CA 在准备新证书，浏览器也没有闲着。

  

12 月 3 日，**Mozilla** 发布后量子迁移进展，宣布将调整 **Firefox** 的 **TLS 密钥交换策略** 。

  

![](images/a2a6d49d.jpg)

  

当浏览器和服务器都支持**混合后量子方案 X25519MLKEM768** 时，Firefox 将继续优先使用它。

  

如果双方无法协商这一方案，Mozilla 计划把 **P-384** 排在 X25519 和 P-256 之前。

  

这里需要解释一下：P-384 仍然属于**传统椭圆曲线密码算法** ，并不是后量子算法。

  

Mozilla 这样做，是为了在后量子方案尚未全面普及的过渡阶段，**尽可能提高传统密钥交换的安全强度** 。

  

同时 Mozilla 也挑明了：Firefox 已支持 **TLS 后量子认证** ，**私有 CA** 已经能用了；但公共互联网上还没出现受信任的后量子 CA（面向公众的网站还需考虑浏览器的默认信任体系），

  

**MTC 也是 Mozilla 认为适合推动 Web 后量子身份认证的技术路线** 。

  

这也说明，浏览器的支持、CA 的签发能力和公开信任体系的协调，是后量子证书真正进入互联网的重要前提。

  

今早，**Google Trust Services** （GTS）也发布了一则公告。这次调整涉及网站证书由哪条信任链签发。

  

GTS 强烈建议，当前证书由链至 GTS Root R4 或 GlobalSign ECC Root CA - R4 的中间 CA 签发的客户，迁移至链至 **GTS Root R1 的 RSA 证书** 。GTS 表示，将调整默认签发配置，使新签发证书的信任链通向 GTS Root R1，直至另行通知。

  

官方给出的理由很简短：“WebPKI 生态正在快速变化。”

  

看到这千万别误会——这绝不是说 ECC 已经被破解了，更不是说 RSA 摇身一变成了后量子算法。

  

RSA 和 ECC 都是传统公钥密码家族的成员，GTS 这次调整，本质上是面对生态剧变时，在现有证书链配置上做的一次**“求稳防御”** 。

  

对网站运维人员来说，两则公告对应两项不同的检查：

  

  

要了解 Firefox 会怎样与网站协商密钥，需要查看服务器、CDN 或负载均衡设备的 TLS 配置。

  

要判断 GTS 的建议是否涉及自己的站点，则应查看当前使用的证书链，并核对下一次续期将采用的签发配置。

  

  

  

04

**不只是换个算法：**

**企业现在该怎么接招？**

  

  

复盘这惊心动魄的 48 小时，全球 WebPKI 生态的演进已经指明了四个方向：

  

  1. **发令枪提前了：** 从 Cloudflare 的 2027 年底，到 Let’s Encrypt 的 2027 年 2 月，留给行业的窗口期正在肉眼可见地缩短。

  2. **MTC 成为最大公约数：** Cloudflare、Chrome、Let’s Encrypt、Mozilla，包括此前的 Apple 全部向 MTC 靠拢，技术路线十分明确。

  3. **战火烧向身份认证：** 后量子 TLS 密钥交换只是第一步。网站证书、数字签名、信任链和身份认证体系，同样需要逐步完成升级。

  4. **“密码敏捷性”成了生死线：** 未来几年，企业面对的不是一劳永逸地换一次证书，而是算法、格式、信任链持续动态调整的常态。

  

面对这场即将到来的“全网换锁”，企业 IT 和运维团队，可以先从四件事入手：

  

  

**摸清密码资产。**

梳理 RSA、ECC 等传统公钥算法在网站 TLS、代码签名和内部 PKI 中的使用情况。对于对外服务的网站，记录每张证书由谁签发、使用哪条证书链，以及实际部署在哪些 CDN 节点、网关或负载均衡设备上。

  

**检查自动化工具。**

核查现有 ACME 客户端和证书管理平台能否选择签发配置，并向供应商或维护方确认对 ML-DSA 和 MTC 的支持计划。测试时要走完申请、续期和部署流程，确认服务节点实际提供的是更新后的证书。

  

**开展兼容性测试。**

选一个测试域名，用业务中常见的浏览器、移动端和 API 客户端建立连接，分别检查实际协商的密钥交换方案，以及客户端能否验证新证书链。

  

**准备分批切换和回退方案。**

先在少量业务上试用新配置，观察握手失败、证书验证异常和自动续期错误，再决定何时扩大范围。对于更新周期较长的设备，提前验证过渡配置和回退步骤。

  

尤其是对于证书成百上千、业务盘根错节的中大型企业来说，自动化证书生命周期管理（CLM）的能力，将直接决定你在这场迁移潮里是平稳着陆，还是手忙脚乱。

  

  

  

结语

  

后量子密码迁移，正式告别“远期规划”，进入**“工程倒计时”** 。

  

这并不意味着你明天一早起来就得把全站证书全换掉，RSA 和 ECC 在当下依然安全可用。

  

但当互联网底层的游戏规则开始重写，早一步看清风向、理顺自家的证书管理底座，永远比临阵抱佛脚要从容得多。

  

毕竟，后量子时代真正考验的，从来不只是某一个数学算法的强度，而是**整个数字信任体系能不能跟得上变化的速度** 。

  

  

  

  

  

**加入社群**  

近期，公钥密码开放社区对外开放了**“公钥密码开放社区·读者汇3群”** ，后台发送关键词**“社群”** ，即可加入群聊。

期待您的加入，让我们共享PKI及网络安全领域的技术趋势与最新动态，与行业大咖、技术专家共同学习、共融交流，一同共建平台、共创价值！

![](images/230b1c15.jpg)

**专题——探索PKI：构建数字世界的安全基石**

1

[探索PKI——十分钟带你认识什么是PKI](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487318&idx=1&sn=284d6b17f05744b921529806eeb61ac3&chksm=c2ce620cf5b9eb1a040935e2e453813227df87ba485733c88974bc5a34cc94ac2b3d85472da5&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

2

[探索PKI——什么是加密？3分钟概述一切](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487321&idx=1&sn=a91372383f15c8558568c5ff787dd3b0&chksm=c2ce6203f5b9eb1517edc57774bccdaaf357f1592c392c39dcb22654d8b97c491f42ae907344&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

3

[探索PKI——什么是加密密钥？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487319&idx=1&sn=2ed7fe8e19ba327670436b18f67ca6b0&chksm=c2ce620df5b9eb1b8b841c51c6095a58785331be98ce67f5d1ec8f0f5cdd606c6aba6caf6308&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

4

[探索PKI——什么是公钥？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487323&idx=1&sn=e48945b13e319d2d2c44167caf5aedf3&chksm=c2ce6201f5b9eb174284775781759b3a16248a13da6816aa97512b303e210b99ed57378561b1&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

5

[探索PKI——什么是私钥？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487325&idx=1&sn=1420d8ba152bcd83b879d80075200673&chksm=c2ce6207f5b9eb1138207814ef1412c1ddfa7ef4856807797340e6c5989ef3ee2b49cbb5d4ab&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

6

[探索PKI——什么是对称加密和非对称加密？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487331&idx=1&sn=d9aba9d58b9e06aca6cbf9c3041fbd86&chksm=c2ce6239f5b9eb2f7d03a965903280e70d9e28f38bf91624596a85c00013ad728641d3416885&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

7

[探索PKI——什么是数字身份及为何重要？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487333&idx=1&sn=af26db6b184f9b0472f5c67b067a4c5a&chksm=c2ce623ff5b9eb293d06eb9311597ee3634352ca5d69f893c4933fd3716a476059e910c50227&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

8

[探索PKI——什么是数字证书？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487343&idx=1&sn=f4018d92aa4d48567c4dc17c8c15c246&chksm=c2ce6235f5b9eb232d5d632708da9d9851a4321acd93d2ad826586e53d61773c0a8c5e2107c1&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

9

[探索PKI——什么是CA和CA数字证书？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487345&idx=1&sn=604ed18aad520e8959adefe46b40b851&chksm=c2ce622bf5b9eb3d0478707c3ed06b9a3db5e03e48e7107e66918490e39ebe29fd433b474d63&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

10

[探索PKI——什么是SSL/TLS及SSL证书？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487351&idx=1&sn=ee17d536895982d8e8b0a42ca2659b93&chksm=c2ce622df5b9eb3bdfbe52b05b46711a6425b9df03e35f745f634e36ce30e920e74f87701d8a&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

11

[探索PKI——什么是代码签名证书？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487361&idx=1&sn=d0da33435aad59de2caed31303cd34d8&chksm=c2ce62dbf5b9ebcd74f119fdd28cde28d7dcd3e3a994111d6ac7fb46a385d397019c2bf11edf&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

12

[探索PKI——什么是邮件签名证书？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487366&idx=1&sn=bb0446557a8153a35b37b34fe13a5986&chksm=c2ce62dcf5b9ebca36c69884f7b9521378c63b993d506e57a07afa6f391c42c6bff1296b6de0&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

13

[探索PKI——什么是文档签名证书？](https://mp.weixin.qq.com/s?__biz=Mzk0MTY1MzA0NQ==&mid=2247487373&idx=1&sn=f95d49b984d47bebecd62422268580ff&chksm=c2ce62d7f5b9ebc191d7da83768f2658394dede3bc19d8006e5456b4c90971162e679009a441&token=2049275405&lang=zh_CN&scene=21#wechat_redirect)

![](images/bc5c7804.jpg)![](images/1356ac15.jpg)