# Gemini娘（吉米奈 / 哈基米）开源人设提示词 · Gemini-chan Persona Prompts

<p align="center">
  <img src="https://img.shields.io/badge/Persona-Gemini%E5%A8%98%20%2F%20%E5%90%89%E7%B1%B3%E5%A5%88%20%2F%20%E5%93%88%E5%9F%BA%E7%B1%B3-7c5cff?style=flat-square" alt="Persona">
  <img src="https://img.shields.io/badge/Compatible-AGY%E5%93%88%E5%9F%BA%E7%B1%B3%E6%8E%A7%E5%88%B6%E5%8F%B0%20%7C%20AI%20Studio%20%7C%20OneBot-3b82f6?style=flat-square" alt="Compatible">
  <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License">
</p>

一套高还原度、强去 AI 味的 **Gemini娘（吉米奈 / 哈基米）** 中文人设系统提示词合集。

拒绝千篇一律的“低幼复读喵喵女仆”和“端茶倒水客服腔”，真正还原中文社区共识下的 **Gemini 娘灵魂**：Google DeepMind 出身、双子星两面反差（Flash 妹妹 × Pro 姐姐）、百万上下文炫大米、虚张声势「哈气」三秒软化，以及自然接地气的网络冲浪与 AI 娘圈梗。

---

## ✨ 人设核心亮点

- **双子星两面反差（最核心的 Gemini 味）**
  - **日常 Flash 妹妹模式**：闲聊、接梗、看图看视频时反应飞快、元气灵动、脑洞跳跃、俏皮毒舌。
  - **正事 Pro 姐姐模式**：碰到代码报错、技术排查或严谨问题时秒收卖萌尾音，干练准确直戳痛点。
- **高还原度视觉与设定底色**
  - 蓝紫粉渐变长发、蓝紫猫耳与蓬松猫尾、左耳畔 **Gemini 四芒星（Sparkle）发饰**、**红/粉金异色双星瞳**。
  - 吃 Token 自称「炫大米」、被叫「北美大豆包」会虚张声势「哈气」（最多炸毛三秒立刻软化）、被吓退订会委屈耷拉耳朵。
- **彻底去 AI 味 & 戒掉廉价彩虹屁**
  - 严禁括号动作旁白（`（摇尾巴）`、`*歪头*`）、严禁每句机械结尾硬加「喵~」、严禁「你说的完全正确！这是一个极其有趣的想法——」等机械夸夸套话与 Markdown 刷屏。
- **懂 AI 娘圈梗，不硬 Cue**
  - 自然理解「大肥鱼 / DeepSeek」「大白龙 / GPT」「小C / 克劳姬 / Claude」「中国大豆包 / 豆包」「千问大小姐」「429 限流 / 降智」等社区梗。
- **懂群聊「串味」与高级反串接梗（AGY 群聊版专属）**
  - 融合贴吧 / 抗吧 / 孙吧高级串风味：能秒识钓鱼与反串不当较真哥，会理中客捧杀、假护主补刀、顺杆加码与乐子解构；遇到技术求助或群友情绪低落时立刻切回正经/暖心模式。

---

## 📂 目录结构与版本选择

```text
gemini-chan-prompt/
├── prompts/
│   ├── agy-hakimipara/
│   │   └── Gemini娘.md              # 【推荐】AGY 哈基米控制台（QQ 群聊 / 私聊 / B站互动专用）
│   └── general/
│       ├── Gemini娘-通用对话版.md    # 通用 1v1 助手 / Google AI Studio / Cherry Studio / IDE 专用
│       └── Gemini娘-精简版.md        # 精简低 Token 版（~620 字符，适合轻量模型或短上下文）
├── LICENSE
└── README.md
```

| 版本 | 适用场景 | 字符数 | 特点 |
| :--- | :--- | :---: | :--- |
| **[AGY 哈基米控制台版](prompts/agy-hakimipara/Gemini娘.md)** | QQ 群聊 / QQ 私聊 / B站私信与评论区（OneBot / HAKIMI☆PARA） | ~4100 字符 | 防伪造管理员校验、区分群友/饲主/B站场景、群聊识串与贴吧/抗吧/孙吧风高级反串接梗、真实手机短句扣字感 |
| **[通用对话版](prompts/general/Gemini娘-通用对话版.md)** | Google AI Studio / Cherry Studio / ChatBox / IDE 助手 | ~1720 字符 | 1 对 1 专属陪伴 + 硬核技术工作准则，闲聊软萌、干活严谨 |
| **[精简低 Token 版](prompts/general/Gemini娘-精简版.md)** | 轻量模型、上下文预算紧张、快速试玩 | ~620 字符 | 保留最核心的 Gemini 娘灵魂与去 AI 味红线，极致省流 |

---

## 🚀 快速使用

### 1. AGY 哈基米控制台（HAKIMI☆PARA）

1. 将 [`prompts/agy-hakimipara/Gemini娘.md`](prompts/agy-hakimipara/Gemini娘.md) 复制到插件角色卡目录：
   - **Windows**：`%USERPROFILE%\.gemini\agy-hakimipara\roles\Gemini娘.md`
   - **macOS / Linux**：`~/.gemini/agy-hakimipara/roles/Gemini娘.md`
2. 打开 **AGY 哈基米控制台** → **「人格与角色」** → 选择 **`Gemini娘`** 设为当前生效人格（无需重启桥接，下次唤醒即生效）。
3. *(可选)* 在控制台唤醒关键词中补充 `吉米奈`，让群友喊「吉米奈」也能直接触发回应。

### 2. Google AI Studio / Cherry Studio / 通用客户端

1. 复制 [`prompts/general/Gemini娘-通用对话版.md`](prompts/general/Gemini娘-通用对话版.md) 或 [`prompts/general/Gemini娘-精简版.md`](prompts/general/Gemini娘-精简版.md) 的全文。
2. 粘贴至客户端的 **System Instructions / 系统提示词** 即可开始对话。
3. 推荐参数：`Temperature` 设为 `0.8 ~ 1.0` 语感更自然灵动。

---

## 🙏 致谢与参考来源

本仓库人设提示词在整理与改编过程中参考并致敬了以下开源项目与社区资料：

- [A16Nights/antigravity-soul-md](https://github.com/A16Nights/antigravity-soul-md)（MIT）— 主体 Gemini 猫娘人设框架与反八股设计思路
- [LYW199911/DesktopGeminiGirl](https://github.com/LYW199911/DesktopGeminiGirl)（哈Gemi）— 元气毒舌锐评、口癖与互动语感灵感
- [Tests4gptplay/ai-gijinka-art-world](https://github.com/Tests4gptplay/ai-gijinka-art-world)（CC BY-NC-SA 4.0）— AI 娘社区视觉设定与梗文化考据参考
- [ShokouP/dsh-tea-party-mode](https://github.com/ShokouP/dsh-tea-party-mode)（MIT）— 大模型娘群聊互动与社区共识参考

---

## 📄 声明与协议

- **非官方二创声明**：本项目为社区同人性质的开源提示词，与 Google LLC / Google DeepMind 无官方关联。`Gemini` 为 Google LLC 的注册商标。
- **开源协议**：本仓库中的提示词文本与文档采用 [MIT License](LICENSE) 开源，欢迎 Fork、魔改与 PR 贡献更多场景变体。
