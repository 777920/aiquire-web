# 智拓 · 线上获客 Agent（在线演示）

面向**品牌方与线下门店**的线上获客运营 Agent。本仓库是可直接打开的**静态演示版**（纯前端，`VITE_PREVIEW_MODE`），完整前后端在私有仓库 `aiquire`。

## 在线体验

| 入口 | 地址 | 说明 |
| --- | --- | --- |
| 主站（完整版） | https://aiquire.xyz | 备案域名 + HTTPS，接口可用 |
| 静态演示（本仓库） | https://777920.github.io/aiquire-web/ | 纯 UI 演示，API 不可达时优雅降级 |

## 演示里能看到什么

- **7 个运营 Agent 角色**：全域获客运营官、小红书种草、抖音短视频、视频号与私域、评论区与私信转化、数据复盘与增长诊断、门店本地获客
- **视频蒸馏入口**：粘贴链接或上传视频 → 字幕提取 / Whisper ASR / 元数据兜底三层降级 → 拆出黄金 3 秒钩子、脚本结构、可复用点与合规风险
- **内容生成闭环**：选题 → 文案 → 脚本 → 发布配置 → 数据看板
- **合规检查**：广告法禁词与平台导流风险提示

## 技术栈

React 18 · Vite · TypeScript · TDesign React（chat / aigc）· Tailwind CSS · GitHub Pages

## 说明

- 本仓库不含后端与任何密钥，仅作公开展示；
- 演示环境的所有生成结果均为预置示例，不代表真实 API 返回；
- 完整版（FastAPI/Express + Supabase + DeepSeek/多模型 + 视频蒸馏工具链）在私有仓库中维护。

---

_相关：StoreGrowthAgent —— 面向店铺的 AI 运营 SaaS，Docker Compose 部署 + 92 个 pytest 用例。_
