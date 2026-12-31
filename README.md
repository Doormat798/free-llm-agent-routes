# 免费使用 DeepSeek / Agent 的 5 条路线对比（2026-12）

> 整理自 2026-12-31 的调研，项目星级、价格、模型版本均为当时信息，可能已变化。

| 路线 | 代表 | 费用来源 | 系统要求 | 靠谱程度 |
|---|---|---|---|---|
| ① 正规低价 API | DeepSeek 官方 `deepseek-flash`（即 V4.1-Flash-1214，输入 2 元、输出 8 元/百万 token，闲时半价）、智谱 GLM-Flash 等免费模型 | 官方定价，很便宜但不是 0 元 | 任意 | ★★★★★ 最稳 |
| ② 网页版登录态做 Agent | `dsh-deepseek-web-login`（392★，DSH 插件）、Cuckoo Code（311★）、EAgentWeb 等 | 0 元，吃 chat.deepseek.com 网页账号（模型也是 V4.1-Flash-1214） | Linux 只能走 DSH web，比较折腾；Cuckoo 只支持 Windows/macOS | ★★☆ 违反用户协议、有封号风险 |
| ③ 借第三方云 Agent 的免费额度 | Cuckoo Code + `cuko-api-provider-capy`，用 Capy.ai 的“6 国带广告免费”DeepSeek V4.1 Flash | 0 元 / 广告 | 插件仅在 Windows 验证、需 Cuckoo | ★☆ 3 星小项目、非官方协议 |
| ④ OFM 聚合网关 | `dsh-our-free-model`（10.3 万★）：DSH 插件 / 桌面端 / 独立本地服务 | 免费车道 + Kilo 免费池（免账号）、复用 TRAE/Qoder 等客户端登录、EAC 协付、自有 Key | 桌面仅 Windows/macOS；**Linux 可试 DSH web 或 Node≥22 的独立服务** | ★★★ 项目成熟，但渠道随时失效、隐私差 |
| ⑤ 现成产品里挑便宜模型 | 豆包工作内置 DeepSeek V4.1 Flash（1214）0.01x 倍率、自动（小额免费） | 平台内按倍率扣费 | 直接用 | ★★★★ 最省事，但低倍率 ≠ 没被降配 |

## 共同提醒

1. **DeepSeek 网页版就是 V4.1-Flash-1214**，没有 V4 Pro。任何“网页版 DeepSeek”项目用的都是同款，别指望更高档。
2. 所有“0 元”路线的本质都是**借用别人家的额度/登录态**，上游一收紧就会失效，只适合尝鲜，不适合当生产力主力。
3. **隐私边界**：OFM 的 Kilo 池可能记录提示词，EAC 协付会把完整请求转给运营方；网页版类项目用的是你本机浏览器登录态。公开任务可以，私人材料、密码、证件别走这些渠道。
4. **Linux 云主机（2 核 3.9GB 内存）现状**：能试的只有 ② 和 ④ 的 DSH web / 独立服务，还比较吃力；③ 基本不支持 Linux。

## 建议顺序

- **日常正式用**：① 官方 API、⑤ 豆包内置 0.01x
- **想折腾、只要免费**：④ OFM 独立服务（别放敏感内容）
- **② 网页版类**：只在 Windows 备用号 / 虚拟机里跑
- **③ Capy Provider**：看看就好，不建议投入

## 参考链接

- OFM：https://github.com/Ebony-Vinyl/dsh-our-free-model
- Capy Provider：https://github.com/wangtunan90/cuko-api-provider-capy
- dsh-deepseek-web-login：https://github.com/cv-superding/dsh-deepseek-web-login
- Cuckoo Code：https://github.com/wangyongpeng90/cuckoo-code
- 视频 1（Cuckoo + Capy）：https://b23.tv/DgIjrrS
- 视频 2（OFM）：https://b23.tv/mPTs8GU
