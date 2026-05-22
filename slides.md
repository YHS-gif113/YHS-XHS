---
theme: seriph
background: https://images.unsplash.com/photo-1611162617474-8b09a10d0e0e
title: 小红书 MCP 自动化服务 | 项目汇报
info: 软件创新思维训练课程作业
class: text-center
transition: slide-left
mdc: true
---

# 小红书 MCP 自动化服务
## 笔记搜索 · 内容抓取 · 评论管理

<div v-click class="mt-6 text-lg opacity-80">
基于 Playwright + FastMCP + Edge 浏览器
</div>

<div v-click class="mt-10">
🚀 全自动 | 可持久化 | 标准化接口
</div>

---
layout: section
---

# 项目介绍与核心价值

---

# 项目背景与目标
<div class="grid grid-cols-2 gap-6 mt-4">

<div v-click class="p-5 rounded-xl bg-gradient-to-br from-blue-500/10 to-blue-600/20 border border-blue-500/20">
<div class="text-xl font-bold mb-2">📌 项目背景</div>
- 小红书数据手动获取效率低
- 缺乏稳定、可复用的自动化工具
- 登录状态频繁失效，使用麻烦
- 课程实践：自动化与服务化结合
</div>

<div v-click class="p-5 rounded-xl bg-gradient-to-br from-purple-500/10 to-purple-600/20 border border-purple-500/20">
<div class="text-xl font-bold mb-2">🎯 项目目标</div>
- 自动登录小红书（持久化）
- 关键词搜索笔记
- 获取笔记正文、作者、时间
- 批量获取评论、自动发布评论
- 封装为标准 MCP 服务
</div>

</div>

---

# 核心功能一览
<div class="grid grid-cols-3 gap-4 mt-6">

<div v-click class="p-4 rounded-xl bg-gradient-to-br from-blue-500/15 to-blue-600/15 text-center">
<div class="text-3xl mb-2">🔐</div>
<div class="font-bold">自动登录</div>
<div class="text-sm opacity-70">支持持久化会话</div>
</div>

<div v-click class="p-4 rounded-xl bg-gradient-to-br from-green-500/15 to-green-600/15 text-center">
<div class="text-3xl mb-2">🔍</div>
<div class="font-bold">笔记搜索</div>
<div class="text-sm opacity-70">关键词批量检索</div>
</div>

<div v-click class="p-4 rounded-xl bg-gradient-to-br from-purple-500/15 to-purple-600/15 text-center">
<div class="text-3xl mb-2">📄</div>
<div class="font-bold">内容获取</div>
<div class="text-sm opacity-70">标题 / 作者 / 正文</div>
</div>

<div v-click class="p-4 rounded-xl bg-gradient-to-br from-orange-500/15 to-orange-600/15 text-center">
<div class="text-3xl mb-2">💬</div>
<div class="font-bold">评论爬取</div>
<div class="text-sm opacity-70">批量获取最新评论</div>
</div>

<div v-click class="p-4 rounded-xl bg-gradient-to-br from-pink-500/15 to-pink-600/15 text-center">
<div class="text-3xl mb-2">✍️</div>
<div class="font-bold">自动评论</div>
<div class="text-sm opacity-70">支持智能发送</div>
</div>

<div v-click class="p-4 rounded-xl bg-gradient-to-br from-teal-500/15 to-teal-600/15 text-center">
<div class="text-3xl mb-2">⚡</div>
<div class="font-bold">MCP 服务</div>
<div class="text-sm opacity-70">标准化接口可被AI调用</div>
</div>

</div>

---
layout: section
---

# 系统架构与技术栈

---

# 技术栈
<div class="grid grid-cols-2 gap-6 mt-6">

<div class="space-y-3">

<div v-click class="flex items-center gap-4 p-4 rounded-lg bg-white/10">
<div class="text-3xl">🐍</div>
<div>
<div class="font-bold">Python 3.10+</div>
<div class="text-sm opacity-70">主开发语言</div>
</div>
</div>

<div v-click class="flex items-center gap-4 p-4 rounded-lg bg-white/10">
<div class="text-3xl">🎭</div>
<div>
<div class="font-bold">Playwright</div>
<div class="text-sm opacity-70">浏览器自动化</div>
</div>
</div>

<div v-click class="flex items-center gap-4 p-4 rounded-lg bg-white/10">
<div class="text-3xl">🔧</div>
<div>
<div class="font-bold">FastMCP</div>
<div class="text-sm opacity-70">服务化封装框架</div>
</div>
</div>

</div>

<div class="space-y-3">

<div v-click class="flex items-center gap-4 p-4 rounded-lg bg-white/10">
<div class="text-3xl">🌐</div>
<div>
<div class="font-bold">Edge 浏览器</div>
<div class="text-sm opacity-70">稳定渲染环境</div>
</div>
</div>

<div v-click class="flex items-center gap-4 p-4 rounded-lg bg-white/10">
<div class="text-3xl">⚡</div>
<div>
<div class="font-bold">Asyncio 异步</div>
<div class="text-sm opacity-70">提升运行效率</div>
</div>
</div>

<div v-click class="flex items-center gap-4 p-4 rounded-lg bg-white/10">
<div class="text-3xl">📂</div>
<div>
<div class="font-bold">本地持久化</div>
<div class="text-sm opacity-70">登录状态自动保存</div>
</div>
</div>

</div>
</div>

---

# 系统架构流程
```mermaid
graph TD
    A[用户/AI客户端] --> B[FastMCP服务]
    B --> C[Playwright+Edge浏览器]
    C --> D[小红书官网]
    B --> E[browser_data/登录缓存]
    B --> F[data/数据输出]
    
    style A fill:#e0f7fa
    style B fill:#f3e5f5
    style C fill:#e8f5e8
    style D fill:#fff3e0
    style E fill:#fff8e1
    style F fill:#e8f5e9
```

---
layout: section
---

# 项目运行演示
1. 服务启动与登录验证
<div class="grid grid-cols-2 gap-6 mt-4">
<div v-click class="p-4 rounded-xl bg-white/5"><div class="font-bold text-center mb-3">✅ FastMCP 服务启动成功</div><img src="/1-mcp-service.png" alt="FastMCP服务启动界面截图" class="rounded-xl shadow-lg w-full h-auto" /></div>
<div v-click class="p-4 rounded-xl bg-white/5"><div class="font-bold text-center mb-3">✅ 小红书扫码登录界面</div><img src="/2-login-qrcode.png" alt="小红书扫码登录界面截图" class="rounded-xl shadow-lg w-full h-auto" /></div>
</div>

---

# 项目运行演示
2. AI 调用与搜索结果展示
<div class="grid grid-cols-2 gap-6 mt-4">
<div v-click class="p-4 rounded-xl bg-white/5"><div class="font-bold text-center mb-3">✅ AI 指令调用</div><img src="/3-ai-command.png" alt="AI指令调用界面截图" class="rounded-xl shadow-lg w-full h-auto" /></div>
<div v-click class="p-4 rounded-xl bg-white/5"><div class="font-bold text-center mb-3">✅ 自动搜索结果返回</div><img src="/4-search-result.png" alt="自动搜索结果返回界面截图" class="rounded-xl shadow-lg w-full h-auto" /></div>
</div>

---
layout: section
---

# 结论与下一步规划
<div class="grid grid-cols-2 gap-6 mt-8"><div v-click class="p-6 rounded-3xl bg-gradient-to-br from-blue-500/10 to-blue-600/10 border border-blue-500/20 shadow-lg shadow-blue-500/10"><div class="text-xl font-bold mb-3">✅ 方案优势</div><div class="text-sm opacity-80 leading-7">- 自动化抓取流程<br>- 标准 MCP 服务接口<br>- 可持久化登录与状态保存</div></div>
<div v-click class="p-6 rounded-3xl bg-gradient-to-br from-purple-500/10 to-purple-600/10 border border-purple-500/20 shadow-lg shadow-purple-500/10"><div class="text-xl font-bold mb-3">🚀 后续优化</div><div class="text-sm opacity-80 leading-7">- 增加多账号管理<br>- 加强异常与反爬处理<br>- 支持更多AI调用场景</div></div></div>
<div v-click class="mt-10 text-center text-white text-lg bg-gradient-to-r from-pink-500 to-orange-500 rounded-full py-4 shadow-xl shadow-pink-500/20">小红书 MCP 自动化服务，已准备好进入演示阶段</div>

---
layout: section
---

# 演示说明与特效展示

<div class="grid grid-cols-2 gap-6 mt-8">
  <div v-click class="p-6 rounded-3xl bg-gradient-to-br from-blue-500/10 to-blue-600/10 border border-blue-500/20 shadow-lg shadow-blue-500/10">
    <div class="text-xl font-bold mb-3">🎬 演示要点</div>
    <div class="text-sm opacity-80 leading-7">
      - 先展示项目背景与目标<br>
      - 再展示核心功能卡片动画<br>
      - 最后展示系统架构流程图
    </div>
  </div>
  <div v-click class="p-6 rounded-3xl bg-gradient-to-br from-green-500/10 to-green-600/10 border border-green-500/20 shadow-lg shadow-green-500/10">
    <div class="text-xl font-bold mb-3">✨ 特效亮点</div>
    <div class="text-sm opacity-80 leading-7">
      - v-click 逐一点击显现<br>
      - 渐变卡片 + 悬停效果<br>
      - Mermaid 流程图可视化
    </div>
  </div>
</div>

<div v-click class="mt-10 text-center text-white text-lg bg-gradient-to-r from-indigo-500 to-purple-600 rounded-full py-4 shadow-xl shadow-indigo-500/20">
  按空格或右键翻页，演示更流畅
</div>

---
layout: end
---

# 谢谢观看

## 小红书 MCP 自动化服务 | 项目汇报

<div class="mt-6 text-lg opacity-80">
软件创新思维训练 · 课程作业
</div>

<PoweredBySlidev mt-10 />