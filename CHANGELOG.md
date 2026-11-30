# 更新日志

版本号 `v主.次.修`。每个版本打 tag 并生成 GitHub Release，可回退：

```bash
git checkout v0.1.0
git checkout main
```

---

## v0.1.0 — 2026-11-30

从 botc-table 拆出的独立数据仓库。

### 爬虫
- `crawler/`：钟楼百科抓取（MediaWiki API），输出角色、夜晚顺序、相克、RAG 语料
- 本地 HTTP 缓存与节流，支持 `--only/--limit/--refresh/--images/--markdown`

### B 站剧本博物馆
- `bili_museum/`：专栏目录抓取、正文解析、剧本数据生成

### 检索
- `rag/`：切块 + BM25 + 向量检索，自带评估集

### 测试
- 57 个离线测试
