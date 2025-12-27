# AI 赋能智慧课程标准脚手架 (Course Template)

![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-green.svg)

## 简介
这是一个标准化的课程仓库模板。旨在帮助教师快速创建一个符合 "AI 赋能智慧课程平台" 数据规范的课程项目。

通过使用本模板，您的课程将自动具备以下特性：
1.  **平台兼容**: 自动被 `smart-course-platform` 识别和加载。
2.  **结构清晰**: 预置了教学大纲、课件、作业、知识库的标准目录。
3.  **AI 友好**: 优化了 Markdown 结构，便于 RAG 引擎索引。

## 目录结构
```text
.
├── course.yaml       # 课程元数据 (名称, 讲师, ID)
├── syllabus.md       # 教学大纲
├── content/          # 章节内容
│   ├── chapter1/
│   │   ├── lesson1.md
│   │   └── assets/
├── knowledge_base/   # RAG 知识库 (PDFs, TXTs)
└── README.md
```

##以此模板创建新课
点击右上角的 **Use this template** 按钮，或者 [点击这里](https://github.com/NCU-AI-Educators/course-template/generate) 开始创建。

## 协议
本模板及基于本模板创作的课程内容，建议遵循 **CC BY-NC-SA 4.0** 协议。
