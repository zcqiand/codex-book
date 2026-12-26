# Codex 從入門到專案實踐 - 程式碼清單

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [Deutsch](README.de.md) | [Español](README.es.md)

## 關於本書

本書是一本系統講解 OpenAI Codex 的實戰入門書。Codex 不是「補全式」的程式碼提示工具，而是能直接操作檔案系統、執行命令、管理 Git 的代理式編碼助手——本書把它的設定體系、擴充套件機制與安全邊界一次講透，幫助開發者真正把 AI 程式設計整合進日常工程流程。

全書以「應用目標驅動」組織：每一章開頭都明確「學完這章你能交付什麼」，且交付目標全部是真實可用的工程成果，而非「瞭解某個概念」。卷一至卷三打牢 CLI、設定、擴充套件與協作基礎，卷四、卷五以兩個完整生產級專案（建築工程實驗室管理系統、SaaS 多租戶統一身份管理平臺）把能力落到真實業務。適合想從「會用補全」進階到「會排程代理」的開發者、技術負責人，以及評估 AI 程式設計工具落地的團隊。

## 本書特點

**第一，應用目標驅動。** 每章從可交付成果出發倒講功能，學完即可在工作中複用，不做引數手冊式的羅列。

**第二，兩個完整生產級專案。** 卷四、卷五繫結兩個真實可跑的 Next.js 15 全棧專案（實驗室管理系統、SaaS 身份平臺），從需求到部署完整走一遍代理式開發流程。

**第三，設定與安全邊界講透。** 多層設定管理、AGENTS.md 規則體系、審批與沙箱模式——不只講「怎麼配」，更講「什麼時候用、不用會怎樣」。

**第四，版本基線最新。** 全書基於 2026 年 5 月的 Codex CLI / App / IDE 擴充套件與 GPT-5.4 模型基線寫作，SDK 覆蓋 TypeScript 與 Python 雙語言。

## 案例倉庫

| 倉庫名 | 說明 |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | 基於 Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM 的建築工程實驗室管理系統實戰專案，覆蓋檢測樣本、檢測專案目錄與報表流程等業務模組 |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | 基於 Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM 的 SaaS 多租戶統一身份管理平臺實戰專案，覆蓋多租戶、JWT 認證、OAuth 令牌與審計攔截 |

> 配套案例倉庫為獨立可跑工程，已凍結 tag，含完整測試與 CI，clone 即跑。

## 程式碼清單說明

本書所有程式碼清單均收錄於本目錄，對應書稿中「程式碼清單 N-M」標題塊。

### 執行環境

```bash
# 环境要求：Node.js 18+（CLI 经 npm 分发；TypeScript SDK 依赖 Node.js 运行时），Python SDK 示例需 Python 3.10+
npm install -g @openai/codex
codex --version
# 项目实战章节（卷四/卷五）依赖案例仓库：clone 后切到冻结 tag，进入项目目录安装依赖
npm install
```

### 目錄結構

```
src/
├── 代码清单2-* … 代码清单41-*   # 第 2-41 章，共 176 个清单文件（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全部清单索引（title/lang/chapter_file/line/extracted_file/source）
```
