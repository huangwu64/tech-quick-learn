# Tech Quick Learn

> AI 时代的程序员技术栈速成工具 —— 把"掌握一项技术"从两周缩短到 30 分钟。

## 这是什么？

这是一个为 **Claude Code** 设计的 Skill。指定一个技术栈（如 Redis、Docker、MyBatis），它会自动搜索网络资料，帮你生成一份精炼的速成文档：

- **面试向**：重原理、设计思想、技术细节、同类对比
- **开发向**：重配置、最佳实践、代码示例、常见坑点
- 开发向的代码示例会根据你指定的语言生成（Java / Go / Python / TypeScript ...）

## 为什么需要它？

传统学一个技术栈：看文档 → 看教程 → 写 Demo → 踩坑 → 复盘，动辄一两周。

AI 时代的方式：**30 分钟读完速成文档，知道它能干什么、怎么用、坑在哪，剩下的代码让 AI 写。**

你需要的不再是"能手写所有 API"，而是"知道什么时候该用什么，以及出问题后怎么指挥 AI 排查"。

## 安装

将 `tech-quick-learn.md` 复制到 Claude Code 的 skills 目录：

**全局安装**（所有项目可用）：

```bash
mkdir -p ~/.claude/skills
cp tech-quick-learn.md ~/.claude/skills/
```

**项目级安装**（仅当前项目）：

```bash
mkdir -p .claude/skills
cp tech-quick-learn.md .claude/skills/
```

## 使用方法

在 Claude Code 对话中输入：

```
快速学习 Redis
```

或更完整地指定：

```
给我一份 Redis 的开发速成文档，用 Java
```

```
帮我了解 Kubernetes，面试向
```

Skill 会自动：
1. 确认方向和语言（如果没说清楚会反问）
2. 搜索网络上的高质量资料
3. 在当前目录下生成 `{技术栈名}-{面试/开发}速成.md`

## 示例输出

查看 `examples/Redis-开发速成-Java.md` —— 这是一个完整的 Redis 开发向速成文档，包含：

- 核心概念地图
- 适用 / 不适用场景
- 生产配置 & 最佳实践
- 10 大常见坑点（含"怎么跟 AI 描述问题"）
- 基础语法（代码块格式，按数据类型分类）
- 4 个实际项目场景（缓存 / 分布式锁 / 排行榜 / 限流，含完整 Java 代码）

## 哲学

> 你不需要能手写所有 API，只需要知道这个技术能干什么、怎么用它解决问题、以及出问题后怎么让 AI 帮你修。

## License

MIT
