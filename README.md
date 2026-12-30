<div align="center">

# 知到智慧树掌握度答题 · AI 自动答题助手

**面向智慧树知识点掌握度练习的轻量自动化用户脚本**  
支持全子域适配 · 批量读题并发搜题 · 后台防冻结常驻 · 多模型兼容 · OCS 冲突治理

<p>
  <img src="https://img.shields.io/badge/版本-2.4.1-18181b?style=flat-square" alt="Version 2.4.1" />
  <a href="https://scriptcat.org/zh-CN/script-show-page/4444"><img src="https://img.shields.io/badge/ScriptCat-安装脚本-10b981?style=flat-square" alt="ScriptCat" /></a>
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/"><img src="https://img.shields.io/badge/协议-CC%20BY--NC--SA%204.0-orange?style=flat-square" alt="License" /></a>
  <a href="https://github.com/Cooanyh"><img src="https://img.shields.io/badge/作者-Coren-52525b?style=flat-square" alt="Author" /></a>
  <a href="https://github.com/Cooanyh/zhihuishu-zhangwodu/issues"><img src="https://img.shields.io/badge/反馈-GitHub%20Issues-71717a?style=flat-square" alt="Issues" /></a>
</p>

<p>
  <a href="#快速上手">快速上手</a> ·
  <a href="#核心特性">核心特性</a> ·
  <a href="#ai-服务商">AI 服务商</a> ·
  <a href="#联网搜题怎么选">联网搜题</a> ·
  <a href="#题库模式配置指南">题库教程</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#赞助支持">赞助支持</a> ·
  <a href="#免责声明">免责声明</a>
</p>

</div>

---

## 核心特性

- **全子域自动兼容**：匹配 `*.zhihuishu.com`，结合 URL 与页面 DOM 双特征自动识别学生首页（`/onlinestuh5`）、掌握度列表（`/study/mastery`、`/study/analysis` 等）、答题页与结算页；无关页面自动隐藏悬浮胶囊，不打扰日常看课。
- **主页多科掌握度看板与一键完成**：在学生首页自动识别所有支持掌握度的智慧慕课，支持后台静默 **「探寻进展」**（前台显示加载遮罩防误点，遇验证码自动弹出对应页面并在验证后支持 **「继续探寻」**）、点击单科 **「直达」**，以及 **「一键完成」** 自动按队列顺序刷完全部课程。
- **批量读题 + 并发搜题 + 单次问 AI**：进入答题页自动一次性采集整页未作答题目，并发 3 路联网搜题后打包发给 AI 极简返回全部答案，大幅减少等待时间；若单题遗漏或遇到懒加载页面则平滑回退逐题模式。
- **后台防冻结常驻运行**：内置 Web Worker 定时器与静音 `AudioContext` 保活机制，切换到其他标签页或最小化窗口时仍可持续自动答题、不卡顿不中断。
- **中性极简 UI（Shadow DOM 完全隔离）**：
  - 悬浮胶囊默认停靠右下角，带柔和外光晕脉冲（可在「配置」中关闭），支持 GPU 合成层顺滑拖拽与位置记忆；
  - 展开面板固定高度、三标签分层（`主页` / `配置` / `帮助`），切换页面零跳动；测试连接、获取模型、测试搜索、刷新题库均在当前卡片就地反馈。
- **防误提交与异常提醒**：默认保留提交前人工确认（可勾选「提交前免确认」开启全自动提交）；遇到未答出、选项状态校验不一致、OCS 冲突或异常暂停时，同时弹出桌面通知与页内提醒条。

---

## 快速上手

1. **安装脚本**  
   在浏览器安装 [ScriptCat（脚本猫）](https://scriptcat.org/) 或 Tampermonkey 扩展，然后前往 [**ScriptCat 发布页 (#4444)**](https://scriptcat.org/zh-CN/script-show-page/4444) 一键安装（或导入本仓库的 [`zhihuishu-zhangwodu.user.js`](./zhihuishu-zhangwodu.user.js)）。
2. **选择答题模式（新手直接用免费模式即可）**  
   打开智慧树课程的「知识点掌握」页面，点击右下角 **「AI 助手」** 胶囊展开面板：
   - **免费 AI**：开箱即用，无需填写 Key；
   - **自定义 AI（更稳更快）**：切到「配置」页，选好服务商并填入 API Key，点击 **「获取模型」** 挑选模型后点 **「测试连接」** 确认通畅。
3. **开始运行**  
   - **在学生首页（`/onlinestuh5`）**：展开面板即可在「各科掌握度看板」查看所有智慧慕课，点 **「探寻进展」** 在后台静默读取各科遗漏/薄弱数（若遇验证码会自动打开验证页，过完验证回本页点「继续探寻」），点单科 **「直达」** 进入练习，或点 **「一键完成」** 按顺序自动刷完所有课程；
   - **在单科掌握度页面**：选择要刷的知识点范围（默认仅刷 **「遗漏点」**，可在「配置」中改为 **「遗漏点 + 薄弱点」**），点击 **「开始自动答题」**。如需无人值守挂机，开启 **「提交前免确认 (全自动)」** 开关即可。

---

## AI 服务商

> 免费代理节点受公共并发限制，高峰期可能出现 502/排队；如追求稳定极速体验，建议申请自有 API Key（[极简 DeepSeek 申请 API 教程](https://zhuanlan.zhihu.com/p/20578265749)）。

| 服务商 | 按 Key 拉取模型 | 服务商自带联网 | 适用场景 |
| :--- | :---: | :---: | :--- |
| **免费模式** | — | 转为免费搜题 | 零配置快速体验 |
| **DeepSeek** | 支持 | 支持 | 性价比高、中文课程题稳定（已自动关闭思考链防截断） |
| **硅基流动 (SiliconFlow)** | 支持 | — | 模型丰富，支持国内高速直连多种开源模型 |
| **智谱 GLM (Zhipu)** | 支持 | 支持 | 中文理解强，支持 GLM-4-Flash 等轻量模型 |
| **OpenAI 兼容** | 支持 | — | 适配 OpenAI 官方及各类 OpenAI 格式中转站 |
| **Anthropic 兼容** | 支持 | — | 适配 Claude 官方及 Anthropic Messages 格式中转站 |
| **Google (Gemini)** | 支持 | 支持 | Key 通过请求头安全传递，支持原生 Search Grounding |

---

## 联网搜题怎么选

在「配置」→「联网搜题增强」中按需选择，默认已开启最省心的免费方案：

| 模式 | 需要额外 Key？ | 说明 |
| :--- | :---: | :--- |
| **免费搜题增强（默认·推荐）** | 否 | 自动通过 Bing / 360 / 百度百科检索参考摘要后再交给 AI 判断 |
| **使用 AI 自带联网** | 否 | 直接开启 DeepSeek / 智谱 / Gemini 原生联网能力（其他服务商自动回退免费搜题） |
| **博查 / Tavily / Serper** | 是 | 适合已有独立搜索 API Key 的进阶用户（博查中文较准，Serper/Tavily 适合综合与英文） |
| **不联网** | 否 | 仅靠 AI 自身知识作答，响应最快 |

---

## OCS 等其他脚本冲突策略

由于浏览器扩展沙箱彼此隔离，本脚本无法从外部关闭 OCS 等其他脚本的后台搜题与自动点击逻辑（即使隐藏对方界面，对方仍会在后台抢答）。因此建议采用以下方式彻底避免冲突：

- **检测到时自动暂停提醒（推荐·默认）**：检测到 OCS 处于活跃状态时自动暂停，避免两边抢点击导致选项出错或误交卷。
- **一键复制 OCS 排除规则（最彻底）**：在面板「配置」→「与 OCS 等其他脚本同时运行怎么处理」点击 **「一键复制排除规则」**，打开 ScriptCat / Tampermonkey → OCS 脚本设置 → **「用户排除（User Excludes）」** 粘贴保存以下规则，即可让 OCS 继续正常挂机看课、仅在掌握度答题页面自动退出：
  ```text
  https://*.zhihuishu.com/study/mastery*
  https://*.zhihuishu.com/study/analysis*
  https://*.zhihuishu.com/exam*
  https://*.zhihuishu.com/pointOfMastery*
  ```
- **不检测**：已在管理器中排除 OCS 或未安装其他答题脚本时可选，零额外开销。

---

## 题库模式配置指南

脚本支持加载远程 JSON 题库，先进行 O(1) 精确匹配，未命中再以长度差剪枝的 Levenshtein 算法做 **90% 相似度模糊匹配**，还支持开启「题库没查到时自动问 AI」。

<details>
<summary>点击展开：4 步配置 GitHub Gist 题库（含标准 JSON 格式）</summary>

#### 第 1 步：准备标准题库 JSON 文件
文件内容必须是一个 JSON 数组，每条包含 `"q"`（完整题干，无需题号）和 `"a"`（单选 `"A"`、多选 `"ABCD"`、判断 `"A"` 对 / `"B"` 错）：

```json
[
  {
    "q": "这里是题目的完整题干，不需要包含题号。",
    "a": "A"
  },
  {
    "q": "这是另一道多选题的题干。",
    "a": "ABCD"
  },
  {
    "q": "这是判断题的题干。",
    "a": "A"
  }
]
```

#### 第 2 步：托管题库（以 GitHub Gist 为例）
1. 登录 [gist.github.com](https://gist.github.com/)，创建一个以 `.json` 结尾的文件（如 `my_quiz_bank.json`）。
2. 粘贴上述 JSON 内容并点击 **Create public gist**。
3. 点击右上角 **Raw** 按钮，复制新页面的纯文本 URL（形如 `https://gist.githubusercontent.com/<user>/<id>/raw/<rev>/my_quiz_bank.json`）。

#### 第 3 步：填入脚本并加载
1. 展开脚本面板，进入「配置」→「本地/远程题库」，粘贴 Raw URL 后点击 **「刷新题库」**。
2. 卡片下方会直接提示加载结果（如 `题库加载成功！共 XXX 条有效记录。`）。
3. 切回「主页」，将答题模式切换为 **「题库」** 即可。

#### 第 4 步：按需开启「题库没查到时自动问 AI」
- **开启（推荐）**：题库优先，未命中自动转由 AI 作答；
- **关闭**：完全依赖本地题库，未命中则跳过该题并暂停提交，避免误交空题。

</details>

---

## 常见问题

- **为什么默认不会自动交卷？**  
  为防止 AI 偶发误答直接影响课程成绩，脚本默认开启提交前 `confirm` 人工确认；需要连续挂机时，在「主页」打开 **「提交前免确认 (全自动)」** 开关即可（状态会持久化记住）。
- **为什么提交过一次且未满分的知识点不会再刷？**  
  为避免同一知识点因未满分而陷入无限重刷死循环，本轮已提交过的卡片会记录在当前标签页会话中；如需重刷，点击主页 **「重置记录」** 即可清零。
- **遇到部分掌握度新页面没反应怎么办？**  
  v2.3.0 已放宽至 `*.zhihuishu.com` 并启用了 URL + DOM 双重识别；如果遇到全新改版界面仍未触发，欢迎在 [GitHub Issues](https://github.com/Cooanyh/zhihuishu-zhangwodu/issues) 附上页面网址与结构截图反馈。

---

## 运行示例

**主页控制面板与批量日志**
<img src="https://raw.githubusercontent.com/Cooanyh/zhihuishu-zhangwodu/main/assets/preview-home.png" width="760" alt="主页控制面板示例" />

**配置页（动态拉取模型 · 就地反馈 · 通俗说明）**
<img src="https://raw.githubusercontent.com/Cooanyh/zhihuishu-zhangwodu/main/assets/preview-settings.png" width="760" alt="配置面板示例" />

**答题页面与右下角外光晕悬浮胶囊**
<img src="https://raw.githubusercontent.com/Cooanyh/zhihuishu-zhangwodu/main/assets/preview-exam-capsule.png" width="760" alt="答题页与悬浮胶囊示例" />

---

## 赞助支持

本脚本永久免费开源、所有功能无任何限制。如果你觉得它帮你节省了时间，或者希望支持免费节点（`api.coren.xin`）与智慧树改版的持续适配，欢迎自愿支持：

<div align="center">
<table>
  <tr>
    <td align="center">
      <img src="https://static.coren.xin/donate/wechat.jpg" width="200" alt="微信赞赏码" /><br />
      <b>微信赞赏码（推荐）</b>
    </td>
    <td align="center">
      <img src="https://static.coren.xin/donate/alipay.jpg" width="200" alt="支付宝收款码" /><br />
      <b>支付宝收款码</b>
    </td>
  </tr>
</table>
</div>

- [☕ 打开独立赞赏页](https://static.coren.xin/donate/index.html)（支持移动端切换与点击放大）
- 也可以通过点个 [GitHub Star](https://github.com/Cooanyh/zhihuishu-zhangwodu) 或在 [ScriptCat 发布页](https://scriptcat.org/zh-CN/script-show-page/4444) 写条好评支持项目。

---

## 免责声明

- 本脚本仅供个人学习与研究网页自动化原理使用，不得将其用于包括但不限于恶意访问、批量数据采集、非授权控制计算机信息系统等违法违规行为。
- 使用本脚本所造成的任何法律风险、经济损失或账号封禁，由使用者自行承担，与作者无关。
- 作者不提供任何违法违规场景的技术指导，也不对任何非学习用途的使用结果负责。
- 本脚本不针对任何特定网站，所有示例仅用于技术演示与学习研究，用户可根据自身需求修改。
- 严禁将本脚本用于任何违反法律法规、侵犯他人权益或违反网站/平台使用协议的行为，所有使用风险由用户自行承担。如您不同意上述条款，请立即删除本脚本并停止使用。

---

<div align="center">
  <sub>基于 <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh">CC BY-NC-SA 4.0</a> 协议开源 · Made by <a href="https://github.com/Cooanyh">Coren</a></sub>
</div>
