---
layout: single
title: "Exocoetidae：给大模型工作流留一个备用入口"
date: 2026-09-08 00:00:00 +0100
permalink: /zh/posts/exocoetidae/
lang: zh-CN
lang_switch: /posts/exocoetidae/
author_profile: true
classes: wide
excerpt: "一个轻量的大模型对话窗口。接上自己的 API，在常用 AI 服务暂时不可用时，多一种继续工作的选择。"
---

2026 年 9 月 3 日，ChatGPT、Claude 和 Grok 在同一时段出现服务故障。对于已经把 AI 用进日常工作的人来说，这意味着正在写的东西、正在讨论的问题，可能突然就没法继续了。[The Register 的报道](https://www.theregister.com/ai-and-ml/2026/09/03/chatgpt-claude-and-grok-all-had-outages-at-the-same-time/5294322)记录了这次时间重叠的中断。

大语言模型正在变成一种基础设施。但基础设施也会出问题。如果平时只通过 ChatGPT 或 Claude 使用大模型，熟悉的入口一旦打不开，手头的工作很容易跟着停下来。

**Exocoetidae 是一个轻量的大模型对话网页：接上自己的大模型 API，就多了一个可以继续工作的窗口。** 写作、翻译、整理想法、讨论代码，都可以从这里接着做。你可以预先配置不同厂商，在需要时切换。

在你授权后，它可以访问选定的本地文件夹，阅读并安全地修改你的文档与代码：修改有校验，完成后可以查看文件差异和改动总结，也可以撤销。你还可以让多个智能体并行分工，例如同时研究资料、修改代码与核对结果，在一个对话窗口里跟进进度。

<p><a class="btn btn--primary" href="{{ '/assets/interactive/exocoetidae.html' | relative_url }}">打开 Exocoetidae 对话窗口</a></p>

## 先准备一个 API：我推荐 DeepSeek

还没有 API key，也可以先用内置的免费兜底模型试聊。它使用 OVHcloud 提供的 `gpt-oss-120b` 匿名通道，有频率限制，等待时页面会排队；适合临时应急，日常使用建议接入自己的 API。[官方使用限制](https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-capabilities)

API 可以理解为使用模型的另一种入口。你在厂商的平台申请一把 API key，填进 Exocoetidae，就能在这个窗口里使用它的模型。通常按实际使用量计费，不等同于聊天网站的会员订阅。

**如果是第一次尝试，我推荐 DeepSeek：先充值 50 元人民币左右，作为日常文字对话的起步预算，可以比较放松地用起来。** 这是一笔建议预算，不是包月或无限额度；能用多久取决于模型、对话长度和使用频率，长文与多步骤任务会花得更多。充值前查看平台的当前价格和余额规则。

1. 打开 [DeepSeek 开放平台](https://platform.deepseek.com/)，注册或登录，充值并创建 API key。
2. 在 Exocoetidae 的「设置 → 模型」选择 DeepSeek，点击「添加」，粘贴 key。
3. Base URL 填 `https://api.deepseek.com`。点击「拉取」获取模型，或按官方文档填写模型名称；例如当前文档中的 `deepseek-v4-flash`。
4. 关闭设置，在对话窗口选择模型，发一句话试试。

官方教程：[首次调用 API](https://api-docs.deepseek.com/zh-cn/)；[模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)。不需要照着教程写代码，把其中的 key、地址和模型名称填进设置即可。

也可以选择其他厂商：

| 厂商 | 官方接入教程 | 在 Exocoetidae 中怎么填 |
| --- | --- | --- |
| Kimi / Moonshot | [创建 key 与首次调用](https://platform.kimi.com/docs/get-api-key) | 选择 Moonshot，填入 key，地址使用 `https://api.moonshot.cn/v1`，模型名称按官方文档填写。 |
| 阿里云百炼 / 通义千问 | [首次调用千问 API](https://help.aliyun.com/zh/model-studio/first-api-call-to-qwen) | 开通百炼并创建 key，选择通义；将 Base URL 改为文档中对应地域、业务空间的 OpenAI 兼容地址，再填写模型名称。 |

key、地址和模型需要属于同一套服务配置。如果连接失败，先检查余额、模型权限和地址；部分厂商可能限制网页直接连接。建议提前发一条测试消息，真正需要备用入口时就不用临时折腾。

## 怎么用

**对话窗口**负责日常使用：新建对话、选择模型、输入问题即可。你可以搜索历史记录，按项目整理对话，上传文字资料，在同一个地方继续讨论。支持 Markdown、公式、修改后重问和对话分支，也可以用临时对话处理不想留在历史里的内容。当前界面以中文为主，提问和回答可以使用中文或英文。

需要处理本地文件时，授权关联对应文件夹，再说明希望阅读或修改哪些文档与代码。完成后查看「本轮改动」中的文件列表、增删行数与逐行差异，需要时撤销。点击文件旁的「下载」即可保存当前文件，不必再去文件夹里寻找。你也可以直接要求多个智能体并行工作。

**跨对话记忆**让长期偏好和已有讨论可以延续到新的对话；全局记忆可在「设置 → 记忆」查看和修改，项目资料则由项目记忆整理。**定时执行**可以直接用自然语言安排，例如“每天下午五点总结这个项目的进展”，并在「设置 → 提醒」管理。页面保持打开时会到点执行；配置推送后，关闭页面也能收到提醒，重新打开页面再执行任务。

**本地体验增强器**是可选项，给这个窗口补充联网搜索、网页读取和关闭页面后的推送提醒。配置好增强服务后，在「设置 → 搜索」填入地址与口令并点击「测试」；需要推送时，再在「设置 → 提醒」订阅。基础对话与页面打开时的定时执行不需要它。

设置与历史记录保存在当前浏览器里；发送问题时，相关内容会交给你选择的模型厂商，使用联网功能时也会交给相应服务。换设备或清理浏览器数据前，可以在「设置 → 数据」导出备份，并保管好导出口令。

我希望 Exocoetidae 是一个平时也愿意打开、需要时已经准备好的小工具。AI 越融入工作，多准备一个入口就越有价值。
