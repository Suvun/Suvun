# Suvun

I build tools for tasks I keep repeating, write up bugs that took more than one try to fix, and publish math notes you can check with a short program.

### A question you can test

You have 1,000 keys in reverse order. Each operation sorts up to 20 adjacent keys. How far should you slide the window each time?

| Stride | Passes | Window sorts |
| ---: | ---: | ---: |
| 10 | 99 | 9,801 |
| **13** | **77** | **5,929** |
| 14 | 84 | 5,964 |

The example uses exact sorting and stops each pass when the window reaches the end. [Try all 19 strides](https://github.com/Suvun/finite-notes/tree/main/notes/P017) · [中文解读](https://github.com/Suvun/finite-notes/blob/main/notes/P017/README.zh-CN.md)

### Notes

- [Finite Notes](https://github.com/Suvun/finite-notes) · Algorithms and discrete mathematics. Each note pairs a proof or a construction with an offline check.
- [Field Notes](https://github.com/Suvun/field-notes) · Debugging stories in Chinese, from audio queues and missed jobs to proxy settings. Each starts with what went wrong.

### Tools

| Project | What it does |
| --- | --- |
| [HotSpot Hunter](https://github.com/Suvun/HotSpot-Hunter) | Track news across sources, analyze topics and send updates. |
| [pdf2word-cn](https://github.com/Suvun/pdf2word-cn) | Convert Chinese PDFs to editable Word documents while preserving page breaks and tables. |
| [opencode-superagent](https://github.com/Suvun/opencode-superagent) | Run OpenCode tasks in isolated sessions and track their results. |
| [reading-skill](https://github.com/Suvun/reading-skill) | Read Chinese texts by topic or chapter and revisit difficult passages. |

Found a counterexample or a bug? Open an issue in the relevant repository with the smallest input that reproduces it.
