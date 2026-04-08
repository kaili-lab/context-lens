# Chrome 划词解释插件学习整理

> 整理日期：2026-04-08  
> 目的：把从技术方案讨论到 Chrome 插件技术栈问答的内容汇总为一份学习文档，便于后续回看。

---

## 1. 当前项目目标

你的目标不是做一个“大而全”的浏览器插件，而是先做一个**可用的 Chrome 划词解释插件**：

- 在网页中划词
- 支持解释单词、词组、句子
- 超过阈值时支持段落翻译
- 未来预留“保存到某个服务”的扩展能力

这个目标决定了设计重点不是花哨 UI，而是：

- 划词能力是否稳定
- 上下文提取是否合理
- AI / 词典调用链路是否清晰
- 后续保存能力是否可扩展

---

## 2. 设计文档讨论后的核心结论

### 2.1 哪些功能应该保留

经过讨论后，确认这两项都应保留：

- **多词选中后的语义判断**
  - 因为你的需求不是纯查单词，而是要理解真实阅读语境中的词组、搭配、表达。
- **150 字符阈值 + 段落翻译模式**
  - 因为阅读时确实会遇到长句和段落，仅做短文本解释不够。

所以这个产品不是“简单查词插件”，而是“阅读理解增强插件”。

### 2.2 结果模型应拆成两类

虽然上述功能保留，但实现时不建议把所有场景混成一种结果结构，应拆分为两种模式：

- **解释模式**
  - 适用于单词 / 词组 / 句子
  - 输出：词典结果（如有）+ AI 上下文解释
- **段落翻译模式**
  - 适用于超阈值文本
  - 输出：整段翻译结果
  - UI 和结果结构独立

这样做的原因是：解释和翻译虽然都来自划词，但语义上是两类任务。

### 2.3 保存抽象不宜做得过重

现阶段更适合的最小保存结构是：

- `selectedText`
- `contextSentence`
- `explanation`
- `sourceUrl`
- `sourceTitle`
- `createdAt`
- 可选：`kind`（`word` / `phrase` / `sentence`）

这个结构已经足以支持后续：

- 本地生词本
- 外部 HTTP 服务
- Notion / Anki / Obsidian / MCP

重点不是一次建模建得多大，而是**保存入口要统一**。

---

## 3. Chrome 插件的技术栈到底是什么

**Chrome 插件不是一个普通前端页面，而是一个运行在浏览器里的小系统。**

它通常由 4 个部分组成：

- `manifest.json`
- `Content Script`
- `Background Service Worker`
- `Options Page`

可以这样类比：

- `manifest.json`：营业执照 / 总说明书
- `Content Script`：前台店员
- `Background Service Worker`：后台协调员
- `Options Page`：设置后台

### 3.1 `manifest.json`

它不是业务代码，而是扩展和浏览器之间的**能力声明文件**。它负责告诉浏览器：

- 插件名称、版本
- 权限
- 可以访问哪些外部域名
- 注入哪些 `content scripts`
- 是否有 `background service worker`
- 是否有 `options page`
- 是否有快捷键命令

Chrome 插件现在应以 **Manifest V3（MV3）** 为基础。

#### 3.1.1 为什么必须配置 `manifest.json`

浏览器不会扫描你的代码自动猜测插件结构，所以必须由 `manifest.json` 显式声明。

它的意义是：

- 告诉浏览器插件有哪些入口
- 告诉浏览器插件拥有哪些权限
- 告诉浏览器该在什么页面注入什么脚本
- 告诉浏览器后台逻辑和设置页在哪里

如果不配置，或配置错误，常见后果是：

- 插件无法加载
- `Content Script` 不会注入网页
- `Background Service Worker` 注册失败
- 设置页打不开
- 快捷键不生效
- 外部请求因权限问题失败

所以可以把它理解成：

> `manifest.json` 不是普通配置文件，而是扩展和浏览器之间的能力契约。

### 3.2 `Content Script`

这是**插件**注入目标网页的脚本，它最适合做：

- 监听划词
- 获取选中文本
- 提取所在句子和上下文
- 计算按钮 / 卡片位置
- 渲染悬浮 UI

适合的技术栈：

- `TypeScript`
- `DOM API`
- `Selection API`
- `Range API`
- `Shadow DOM`
- 原生 CSS

这里不一定非要 React。对划词悬浮层来说，**原生 DOM + Shadow DOM** 往往更轻、更稳。

#### 3.2.1 `Selection API` 是什么

`Selection API` 用来读取用户当前在页面中选中的内容。

在你的插件里，它主要负责：

- 判断用户是否真的划了词
- 读取选中的原始文本
- 拿到当前选区对象

它更像是在回答：

- 用户现在选中了什么
- 当前是否存在有效选区

#### 3.2.2 `Range API` 是什么

`Range API` 表示文档中的一段连续内容范围。

在你的插件里，它主要负责：

- 从选区中拿到具体范围
- 获取选区的位置信息
- 计算按钮或卡片应该显示在哪里

可以简单理解为：

- `Selection API` 更像“选中了什么”
- `Range API` 更像“选中的内容在页面哪里”

#### 3.2.3 `Shadow DOM` 是什么

`Shadow DOM` 是浏览器提供的一种样式和 DOM 隔离机制。

在你的插件里，它的价值非常高，因为你要把插件 UI 插入到“别人家的网页”里。

它主要解决：

- 宿主网页 CSS 污染插件样式
- 插件样式反过来影响网页
- 插件浮窗在不同网站上样式不稳定

所以对悬浮卡片类插件来说，`Shadow DOM` 是很实用的技术。

### 3.3 `Background Service Worker`

这是插件后台运行的逻辑层。它不是服务器，而是运行在浏览器里的**本地后台协调器**。

它最适合做：

- 统一网络请求
- 统一读取配置
- 统一处理鉴权
- 统一错误处理
- 作为“保存到外部服务”的入口

适合的技术栈：

- `TypeScript`
- `fetch`
- `chrome.runtime`
- `chrome.storage`

#### 3.3.1 `runtime.sendMessage` 是什么

`runtime.sendMessage` 是扩展中最常见的消息通信方式之一。

因为插件不是一个单页面应用，而是多个上下文协同工作，所以它们之间需要通信。

在你的插件里，它最常见的用途是：

- `Content Script` 把划词请求发给 `Background`
- `Background` 返回词典 / AI 结果
- `Options Page` 更新配置后通知后台刷新状态

它可以理解为插件内部的“发消息”机制。

#### 3.3.2 什么叫“扩展侧上下文”

“扩展侧上下文”指的是**属于扩展自身的运行环境**，而不是宿主网页环境。

通常包括：

- `Background Service Worker`
- `Options Page`
- `Popup`
- `Side Panel`

这些环境都属于扩展自己的上下文。

对你的项目来说，最重要的扩展侧上下文就是：

- `Background Service Worker`

因为它最适合作为统一请求入口。

### 3.4 `Options Page`

它不是传统业务管理后台，更像“插件设置页 / 配置中心”，适合做：

- 配 AI 预设
- 配语言模式
- 配阈值
- 配触发方式
- 展示错误状态

适合的技术栈：

- `React`
- `TypeScript`

所以你的项目可以这样分工：

- `Content Script`：原生 DOM + TS
- `Background`：TS
- `Options Page`：React + TS

---

## 4. 为什么要有 `Background Service Worker`

### 4.1 它出现的背景

- Chrome 在 Manifest V3 里把以前的长期驻留 `background page` 换成了 `service worker`
- 主要目标是性能、隐私、安全
- 所以它的出发点不是“更强”，而是“更省、更安全、更受控”

### 4.2 对你的项目来说，它是不是必须的

理论上不是所有插件都必须有它，但对你的插件来说，它非常合适，因为你需要：

- 调 AI API
- 调词典 API
- 将来可能调外部保存服务
- 管理配置
- 统一处理错误

所以它不只是“结构更优雅”，而是**职责上天然适合放中间层**。

### 4.3 它不是服务器

要特别注意：

- 它不是公网服务
- 它不能替代后端
- 它不提供真正的服务端安全边界

更准确的理解是：

> `Background Service Worker` 是浏览器里的本地后台协调器，不是云上的 serverless，也不是 Node.js 服务器。

---

## 5. 为什么外部请求更适合走 `Background`

### 5.1 原因

`Content Script` 运行在网页环境附近，更适合做交互，不适合成为统一网络层。

对你的项目，更推荐的链路是：

`Content Script -> Background Service Worker -> 外部 API -> Background -> Content Script`

### 5.2 这样做的好处

- 网络逻辑集中
- 配置读取集中
- token 管理集中
- 错误处理集中
- 后续换 AI / 词典 / 保存服务时改动更小

### 5.3 为什么对外请求不放在 `Content Script` 中

这里要特别理解一句话：

> `Content Script` 虽然在网页里运行，但它发请求时仍有网页上下文限制；跨域外部请求更适合放到扩展侧上下文，并配好 `host_permissions`。

这句话拆开解释是：

- `Content Script` 运行位置靠近网页，它最适合做 DOM 交互
- 它不应该被当成统一外部 API 网关
- 需要跨域访问 AI / 词典 / 你自己的后端时，更推荐放到扩展自己的上下文里处理
- 对你的项目，最合适的扩展侧上下文就是 `Background Service Worker`

所以工程上推荐：

- `Content Script` 负责采集划词、上下文、页面信息
- `Background Service Worker` 负责真正发外部请求

### 5.4 `host_permissions` 是什么，配在哪里

`host_permissions` 是扩展对外部站点访问权限的声明。

它配置在：

- `manifest.json`

它的意义是告诉浏览器：

- 这个扩展需要访问哪些站点或域名

例如你未来要访问：

- AI 服务域名
- 词典服务域名
- 你自己的后端服务域名

通常都需要在 `manifest.json` 中声明到 `host_permissions` 里。

如果没配，或者配错了，常见后果是：

- 请求失败
- 权限不足
- 某些 API 行为不符合预期

所以“把请求放到 `Background`”和“正确声明 `host_permissions`”是配套关系。

### 5.5 如何对接外部登录服务

更推荐的方式是：

- 登录后，把用户 `access token` / `refresh token` 存到 `chrome.storage`
- 再把敏感存储的访问范围限制到 `TRUSTED_CONTEXTS`
- 之后由 `Background Service Worker` 统一读取 token，统一请求你的外部服务
- `Content Script` 不直接接触 token，只发“我要查词 / 我要保存”这样的业务请求

典型请求链路如下：

- `Content Script -> Service Worker -> 读 chrome.storage -> 带 token 请求外部服务 -> 返回结果`

这样做的原因是：

- `Content Script` 不适合直接持有认证信息
- token 集中在后台层更清晰
- 后续换后端、加重试、加统一错误处理都更顺

---

## 6. 快捷键为什么有两种实现思路

这个问题在讨论中也出现了修正。

### 6.1 方案 A：Chrome Commands 快捷键

通过 `manifest` 里的 `commands` 定义快捷键。

特点：

- 属于 Chrome 扩展官方机制
- 用户可在 `chrome://extensions/shortcuts` 中修改
- 更标准

局限：

- 不等于你可以在插件自己的 `Options Page` 里自由录入任意按键

### 6.2 方案 B：页面内热键

由 `Content Script` 自己监听网页中的键盘事件。

特点：

- 可以在插件自己的设置页里配置
- 灵活

局限：

- 容易与网页自身快捷键冲突
- 焦点在输入框、编辑器时处理更复杂

### 6.3 当前结论

当前更推荐方案 A，也就是优先使用 Chrome 官方 `commands` 能力。

---

## 7. `chrome.storage.local` 和网页 `localStorage` 不是一回事

### 7.1 网页 `localStorage`

- 是 Web Storage API
- 属于网页自己的 origin
- 同步 API
- 只能存字符串

### 7.2 `chrome.storage.local`

- 是 Chrome 扩展自己的存储 API
- 属于扩展上下文
- 异步 API
- 更适合扩展多上下文共享
- 可以存 JSON 风格数据

### 7.3 为什么不能混用

在 `Content Script` 里：

- 访问网页的 `localStorage`，拿到的是宿主网页的数据
- 访问 `chrome.storage.local`，拿到的是插件自己的数据

因此：

- 插件设置和插件认证信息，不应依赖网页 `localStorage`
- 应使用 `chrome.storage.*`

---

## 8. 插件中的存储该怎么分层

最开始容易误以为“既然 `service worker` 不能可靠存内存，那所有东西都塞 `chrome.storage.local` 就行”。
实际上不是，Chrome 插件有多种存储，各自职责不同。

### 8.1 `chrome.storage.sync`

适合：

- 非敏感用户设置
- 希望跨设备同步的偏好配置

例如：解释语言、触发方式、阈值。

### 8.2 `chrome.storage.local`

适合：

- 本机持久化数据
- 相对敏感但又需要长期保留的信息

例如：AI 配置、用户 ID、`refresh token`、本地缓存。

### 8.3 `chrome.storage.session`

适合：

- 当前浏览器会话内的临时状态
- 短期访问凭据

例如：`access token`、会话级缓存。

它的价值在于：

- 比 `service worker` 自身内存更稳
- 又不需要像 `local` 一样长期落盘

### 8.4 IndexedDB

适合：

- 大量结构化数据
- 历史记录
- 生词本缓存
- 离线存储

如果未来你存很多查询历史、句子收藏、解释记录，它可能比 `chrome.storage.local` 更合适。

### 8.5 一个实用分层方案

对你的插件，更合理的分层是：

- `sync`：非敏感偏好设置
- `local`：长期配置、`refresh token`、业务缓存
- `session`：`access token`、会话级状态
- `IndexedDB`：大体量历史数据（未来需要时再上）

---

## 9. `chrome.storage` 存储有没有暴露风险

结论不是“绝对安全”，也不是“网页随便能读”。

### 9.1 网页恶意脚本能直接读 `chrome.storage.local` 吗

通常不能像读网页 `localStorage` 那样直接读。原因：

- 插件和网页不是同一个安全上下文
- `Content Script` 也运行在隔离环境中

### 9.2 为什么仍然不能把它当保险箱

- `storage.local` / `storage.sync` 默认可能对 `content scripts` 可见
- 如果内容脚本设计不严谨，敏感信息可能被不安全桥接出去
- 它不是后端级别的机密存储

所以更稳妥的实践是：

- token 不直接交给 `Content Script`
- 尽量让 `Background Service Worker` 统一访问
- 使用 `setAccessLevel()` 收紧访问范围

---

## 10. `service worker` 会休眠，这到底影响什么

### 10.1 `service worker` 休眠的定义

Chrome 扩展的 `service worker` 是按需运行的，不会常驻，常见结束条件包括：

- 空闲约 30 秒
- 单次事件处理超过 5 分钟
- 单次 `fetch()` 响应时间过长

### 10.2 这会带来的真实影响

影响不只是“不能放内存”，而是：

- 不能依赖全局变量常驻
- 不能把关键状态只存在进程内内存中
- 每次唤醒都要能独立完成工作

### 10.3 推荐的认证存储方式

未来如果有外部服务和用户系统，一个比较稳的设计是：

- `access token`：放 `chrome.storage.session`
- `refresh token`：放 `chrome.storage.local`

工作方式：

1. 用户登录
2. 保存 `access token` 到 `session`
3. 保存 `refresh token` 到 `local`
4. 之后 `service worker` 每次处理请求：
   - 先从 `session` 读取 `access token`
   - 如果不存在或已过期
   - 用 `local` 中的 `refresh token` 刷新
   - 拿到新 token 后继续请求

这样即使 `service worker` 休眠，也不会要求用户重新登录。

### 10.4 能不能控制它不休眠

不应该按“让它常驻”来设计。正确做法是：

- 假设它随时会停
- 数据放持久层
- 事件驱动处理

---

## 11. 如果以后加了外部服务，还需不需要 `service worker`

需要，通常两者不是替代关系。

### 11.1 `service worker` 负责什么

- 插件内部消息流转
- 调用外部服务
- 读取本地设置
- 处理 token
- 做统一错误处理

### 11.2 外部服务负责什么

- 用户系统
- 数据库存储
- 多端同步
- 真正的服务端安全边界
- 保存记录、统计、账号数据

### 11.3 它们的关系

- `service worker`：浏览器里的本地控制器
- 外部 server：互联网上的真正后端

所以：

- 外部服务不能替代插件内 `service worker`
- `service worker` 也不能替代真正后端

---

## 12. `Options Page` 应该如何理解

你问它是不是相当于管理后台，答案是：

- 可以类比成“设置后台”
- 但不是典型业务后台

它更像：

- 设置页
- 偏好中心
- 配置页

对你的插件来说，`Options Page` 就是管理这些内容：

- AI 预设
- 语言模式
- 字符阈值
- 触发方式
- 快捷键说明
- 错误提示

---

## 13. 构建工具：Plasmo 和 WXT 怎么理解

这两个都不是 Chrome 本身提供的，而是开发插件用的工程化框架。它们帮你处理：

- 多入口打包
- TS 编译
- React / Vue 页面支持
- `manifest` 管理
- 开发期热更新

### 13.1 Plasmo

可以理解成：

- 扩展开发味道更浓
- 上手快
- 对 React 比较友好
- 做 MVP 容易

适合：

- 想快速搭一个可运行扩展
- 不想自己折腾太多底层构建细节

### 13.2 WXT

可以理解成：

- 更贴近 Vite 生态
- 更现代的通用前端工程风格
- 多浏览器思路更明显

适合：

- 想做长期工程化
- 更在意通用性和可扩展性
- 更习惯 Vite 思维

### 13.3 当前判断

如果只问“哪个更通用、更轻量”：

- **更通用**：倾向 `WXT`
- **更快做 MVP**：`Plasmo` 也很合适

这不是绝对结论，而是基于目前讨论内容的工程判断。

---

## 14. 对当前项目的推荐技术组合

如果以“先做出一个稳定可用的 MVP”为目标，推荐组合如下：

- `Manifest V3`
- `Content Script`：`TypeScript + DOM API + Selection API + Range API + Shadow DOM`
- `Background Service Worker`：`TypeScript + fetch + chrome.runtime + chrome.storage`
- `Options Page`：`React + TypeScript`
- 构建工具：`Plasmo` 或 `WXT`

如果偏稳妥易上手：

- 可以先选 `Plasmo`

如果偏长期工程化：

- 可以优先考虑 `WXT`

---

## 15. 一次完整请求链路应该长什么样

你的插件最典型的一次工作流程，可以这样理解：

1. 用户在网页里选中英文内容
2. `Content Script` 检测到划词
3. `Content Script` 提取：
   - 选中文本
   - 所在句子
   - 前后文
   - 选区位置
   - 页面标题和 URL
4. `Content Script` 显示触发按钮或直接显示浮窗
5. 用户点击触发
6. `Content Script` 通过 `runtime.sendMessage` 把请求发给 `Background Service Worker`
7. `Background` 读取设置和认证信息
8. `Background` 调用：
   - 词典 API
   - AI API
   - 未来也可调用保存服务
9. `Background` 统一整理结果
10. 返回给 `Content Script`
11. `Content Script` 渲染卡片
12. 用户点击“保存”时，再由 `Content Script -> Background -> 本地/外部服务`

这条链路说明了一点：

> 你的插件真正的核心，不是某一个页面，而是多个运行环境之间的协作。


### 15.1 以 context-lens 为例的一次完整技术链路图解

下面用“用户在网页中划词并点击解释”这条主链路，把前面提到的技术点串起来。

#### 第 1 步：用户在网页中划词

发生位置：

- Content Script

这里会用到：

- Selection API
- Range API

要做的事：

- 监听用户鼠标抬起、选区变化等事件
- 用 Selection API 判断用户是否真的选中了文本
- 读取选中的原始文本
- 用 Range API 获取选区范围和矩形位置

这一步解决两个问题：

- 选中了什么
- 选中的内容出现在页面哪里

#### 第 2 步：提取上下文

发生位置：

- Content Script

这里会用到：

- DOM API
- 页面文本节点遍历逻辑

要做的事：

- 找到选中内容所在的最近块级元素
- 提取当前句子
- 视情况提取前一句、后一句
- 组合成 AI 所需上下文

在 context-lens 里，这一步的目标不是单纯“拿词”，而是拿到：

- selectedText
- contextSentence
- surroundingContext
- sourceUrl
- sourceTitle

#### 第 3 步：渲染触发按钮或浮窗骨架

发生位置：

- Content Script

这里会用到：

- Range API
- Shadow DOM
- 原生 DOM / CSS

要做的事：

- 根据选区矩形坐标决定按钮或卡片显示位置
- 判断显示在选区上方还是下方
- 创建插件自己的 UI 容器
- 使用 Shadow DOM 隔离样式

这一步的意义是：

- 保证 UI 定位正确
- 保证样式不被宿主网页污染

#### 第 4 步：把解释请求发给后台

发生位置：

- Content Script -> Background Service Worker

这里会用到：

- untime.sendMessage

要做的事：

- 把当前划词请求发给后台
- 请求体通常包含：
  - selectedText
  - contextSentence
  - surroundingContext
  - sourceUrl
  - sourceTitle
  - 当前模式（解释 / 段落翻译）

这一步的本质是：

- 页面交互层不直接调外部服务
- 而是把任务交给扩展后台协调层

#### 第 5 步：后台读取配置

发生位置：

- Background Service Worker

这里会用到：

- chrome.storage.sync
- chrome.storage.local
- chrome.storage.session

要做的事：

- 读取当前激活的 AI 配置
- 读取解释语言、阈值等设置
- 如果以后有用户系统，再读取 token

一个常见分工是：

- sync：解释语言、阈值、触发方式
- local：AI 配置、efresh token
- session：ccess token

#### 第 6 步：后台请求外部服务

发生位置：

- Background Service Worker

这里会用到：

- etch
- host_permissions

要做的事：

- 请求词典服务
- 请求 AI 服务
- 未来也可以请求你自己的保存服务

这里要注意两点：

- 真正发请求的是扩展侧上下文
- manifest.json 里要提前配好 host_permissions

可以把它理解成：

- Background 负责“怎么请求”
- manifest.json 负责“有没有权限请求”

#### 第 7 步：后台整理结果并返回

发生位置：

- Background Service Worker

要做的事：

- 统一处理成功 / 失败结果
- 合并词典结果和 AI 结果
- 区分解释模式与段落翻译模式
- 返回前端可直接渲染的数据结构

这一步的意义是：

- 前端显示层不用关心每个外部接口的细节
- 页面侧只拿统一结果模型

#### 第 8 步：前台渲染最终卡片

发生位置：

- Content Script

这里会用到：

- Shadow DOM
- 原生 DOM / CSS

要做的事：

- 渲染词典释义
- 渲染 AI 上下文解释
- 在长文本场景下切换成段落翻译 UI
- 处理关闭、重试、保存等交互

#### 第 9 步：用户点击保存

发生位置：

- Content Script -> Background Service Worker

这里会用到：

- untime.sendMessage
- chrome.storage 或外部服务请求

要做的事：

- 前台把当前条目的最小保存对象发给后台
- 后台决定：
  - 保存到本地
  - 或发到外部服务

建议保存对象最少包含：

- selectedText
- contextSentence
- xplanation
- sourceUrl
- sourceTitle
- createdAt
- 可选：kind

#### 第 10 步：为什么这条链路值得这样拆

这条链路背后的核心思想是“分层职责清晰”：

- Content Script：负责网页交互和展示
- Background Service Worker：负责请求、配置、鉴权、保存协调
- manifest.json：负责能力声明和权限声明
- 外部服务：负责真正持久化、用户系统和同步

如果把这些职责混在一起，常见问题会是：

- UI 和网络逻辑耦合太重
- token 暴露面过大
- 跨域和权限问题难排查
- 后续接入保存服务时改动范围过大

所以对 context-lens 这样的插件来说，这种分层不是“为了形式”，而是为了让 MVP 能自然长成后续版本。---

## 16. 当前最重要的工程原则

把目前讨论压缩成几条最值得记住的话：

- Chrome 插件不是一个页面，而是多个运行环境协作。
- `Content Script` 负责页面交互，`Background` 负责协调和请求，`Options Page` 负责配置。
- `Background Service Worker` 不是服务器，只是浏览器里的本地后台协调器。
- 外部服务加进来后，`service worker` 仍然有价值，两者不是替代关系。
- 不要把关键状态只放在 `service worker` 内存里。
- 插件存储要分层使用：`sync / local / session / IndexedDB` 各有职责。
- 快捷键要区分 `commands` 和“页面内热键”。
- 保存能力先做最小抽象，不要过度设计。

---

## 17. 后续学习建议

如果后面继续学习这个项目，建议按这个顺序推进：

1. 先理解 `manifest.json`
2. 再单独做 `Content Script` 的划词与卡片定位
3. 再接 `Background Service Worker` 跑通一次请求链路
4. 再补 `Options Page`
5. 再设计保存能力
6. 最后再考虑用户系统和外部服务

这样学习会比一开始就把所有概念混在一起更容易掌握。

---

## 18. 参考资料

以下是本轮讨论中反复参考的官方资料和框架文档：

- Chrome Manifest: https://developer.chrome.com/docs/extensions/reference/manifest
- Manifest V3: https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3
- Content Scripts: https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts
- Service Worker 概念: https://developer.chrome.com/docs/extensions/develop/concepts/service-workers
- Service Worker 生命周期: https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle
- Network Requests: https://developer.chrome.com/docs/extensions/develop/concepts/network-requests
- Commands API: https://developer.chrome.com/docs/extensions/reference/commands
- Storage API: https://developer.chrome.com/docs/extensions/reference/api/storage
- StorageArea: https://developer.chrome.com/docs/extensions/reference/api/storage/StorageArea
- Storage and cookies: https://developer.chrome.com/docs/extensions/develop/concepts/storage-and-cookies
- Options Page: https://developer.chrome.com/docs/extensions/develop/ui/options-page
- Plasmo: https://docs.plasmo.com/
- WXT: https://wxt.dev/guide/introduction

