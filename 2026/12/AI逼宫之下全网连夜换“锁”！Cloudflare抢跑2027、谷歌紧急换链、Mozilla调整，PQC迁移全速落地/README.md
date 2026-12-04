# 归档说明与核验提示

- 原文：https://mp.weixin.qq.com/s/dvNBvGRlDC2hu_1BlGD0MA
- 本目录保存文章 Markdown 及 11 张原始配图；配图扩展名已按实际文件格式修正。原文的观点和措辞保留，不代表均已证实。

## 核验与使用提示

- [Cloudflare 官方路线图](https://blog.cloudflare.com/project-quantum-leap/)确认将其自身产品和内部基础设施全面迁移目标从 2029 年提前至 2027 年底；这是企业目标，不是整个互联网的统一截止日期。其 73% 指浏览器连接至 Cloudflare 的口径，不等于全球互联网连接的 73%，也不意味着这些连接已采用后量子身份认证。
- [Let’s Encrypt 官方公告](https://letsencrypt.org/2026/12/03/crypto-algorithms.html)称计划争取 2027 年 2 月初普遍提供 MTC，但明确未承诺具体日期，取决于工程进展与根证书计划及浏览器等生态协调。MTC 仍在 [IETF 草案](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)阶段，并非全网普及的既成事实。
- [Google Trust Services 公告](https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults)现称暂时停止 ECDSA 签发，待新的 P-384 或更强的中间 CA 部署；RSA 签发近期不变，MTC 测试端点计划于 2027 年 1 月开放。原文关于迁移至 R1 的说法应结合最新公告和具体证书服务配置复核，不能理解为 RSA 已变成后量子算法，也不能据此断定 ECC 已被破解。
- [CISA 等机构联合声明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)称部分现用密码技术受到新发现影响，但目前评估不是立即、广泛的威胁；具体算法及研究细节未公开，无法据此判定 RSA-2048 或 ECC 已被通用破解。文章对未披露研究主体的推断不应视为已证实事实。
- 迁移时应分别验证客户端→CDN、CDN→源站的密钥交换与身份认证；盘点证书链、自动续期、TLS 中间设备和旧客户端，在灰度、监控及回滚条件满足后分批上线。P-384 是经典椭圆曲线，并非后量子算法。
