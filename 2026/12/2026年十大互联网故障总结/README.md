# 归档说明

- 原文：[2026年十大互联网故障总结](https://mp.weixin.qq.com/s/z9m0vF2m3ybDXi4M7WUopQ)
- 文章回顾作者选择的十起故障，讨论回滚后遗留状态、维护期容量、多模型共享依赖和 AI 长任务的恢复与按时交付。
- 文中 40% 是作者选取的十起案例中四起与大模型直接相关，并非全年互联网故障的统计占比。

## 来源核验与引用边界

- [Cloudflare 2026-02-20 官方复盘](https://blog.cloudflare.com/cloudflare-outage-february-20-2026/)：约 1,100 条 BYOIP 前缀被撤回，约占其 4,306 条 BYOIP 前缀的 25%；总故障时长 6 小时 7 分钟。部分前缀恢复需要重建服务绑定。
- [OpenAI 2026-07-25 故障官方复盘](https://status.openai.com/incidents/01KYCGY017EG43XZS6GFVXA8VH/write-up)：配置更新与内部服务不兼容，服务于 PDT 04:58 恢复；具体细节请以官方复盘为准。
- [WIRED 9 月 3 日同期故障报道](https://www.wired.com/story/nobody-is-saying-why-openai-and-anthropic-had-outages-today/)：OpenAI 指出路由错误，SpaceX 称 Grok 问题源于 Memphis 算力中心故障；OpenAI 和 Anthropic 没有确认共同故障源。原文关于 R2 的内容是共享依赖示例，不能据此认定这三家故障由 R2 引起。
- 其他案例、国内平台身份、故障根因和精确时间尚未逐项核验；用于论文时应回溯原始状态页或官方复盘，区分事实与作者推测。
