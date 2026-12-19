# 核验与阅读提示

- 原文：https://mp.weixin.qq.com/s/qls59Ff0Dir0lYCkhsLomQ
- 项目一手来源：[Anthropic Rattle README](https://github.com/anthropics/rattle)；[信任模型](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)。
- Rattle 是研究预览，官方称不维护、不接受贡献，也明确不适用于生产或验证恶意代码。AnTT 和 Rattle 存在已知缺口，形式化证明受可信工具链、环境假设及规格本身约束。
- 快于 Rust 10 倍及增量编译低于 100 毫秒是项目目标，并非已验证成绩。zlib 约 1.5 倍、光线追踪性能是初步基准，不能直接外推。
- 官方明确：源码到 MIR 的前端目前仍需信任；对 x86/Linux 模型与真实硬件一致性的验证以测试而非证明为基础。形式化证明不意味着绝对安全，也不保证需求规格正确。
- AnTT 检查了广义黎曼猜想的既有 Lean 证明的翻译；该证明尚未经过同行评审，不能视为数学界已确认解决。
