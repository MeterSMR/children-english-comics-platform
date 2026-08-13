# PoC Python Scaffold Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 建立用于 Gemini 与生图 API 验证的 Python PoC 目录骨架，并将当前项目首次发布到指定 GitHub 仓库。

**Architecture:** PoC 实验代码与未来正式产品代码隔离；提示词、脚本、样本说明和结果分别保存。真实密钥与生成物默认不进入版本库，只提交可复现的结构、说明和占位文件。

**Tech Stack:** Python、Git、GitHub。

---

### Task 1: 创建 PoC 骨架

**Files:**
- Create: `poc/README.md`
- Create: `poc/prompts/.gitkeep`
- Create: `poc/scripts/.gitkeep`
- Create: `poc/cases/inputs/.gitkeep`
- Create: `poc/cases/outputs/.gitkeep`
- Create: `poc/results/.gitkeep`
- Create: `tests/.gitkeep`

**Step 1:** 创建目录和占位文件。
**Step 2:** 检查目录层级与已有文档不冲突。

### Task 2: 添加安全与项目说明

**Files:**
- Create: `.gitignore`
- Create: `.env.example`
- Create: `README.md`

**Step 1:** 忽略 `.env`、密钥、缓存、虚拟环境和 PoC 生成物。
**Step 2:** 只在 `.env.example` 中声明变量名，不填写真实值。
**Step 3:** 在 README 中说明项目目标、当前阶段和目录用途。

### Task 3: 初始化并发布 Git 仓库

**Step 1:** 检查待提交文件和敏感信息。
**Step 2:** 初始化 `main` 分支并配置目标远程仓库。
**Step 3:** 提交当前项目骨架。
**Step 4:** 推送到 `MeterSMR/children-english-comics-platform`。
**Step 5:** 核对本地 HEAD 与远程分支一致。
