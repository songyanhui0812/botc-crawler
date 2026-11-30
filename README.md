# botc-crawler

《血染钟楼 / 染·钟楼谜团》中文社区数据的采集与检索工具，**独立于说书人应用**。

产出的小体积 JSON 会被复制到 `botc-table`（说书人魔典）仓库的 `data/` 目录，供面板构建时内嵌。

## 模块

| 目录 | 作用 |
| --- | --- |
| `crawler/` | 抓取「钟楼百科」MediaWiki 页面，解析角色、夜晚顺序、相克等，输出 `data/index.json`、`data/night_order.json`、`data/jinx.json` |
| `bili_museum/` | 抓取 B 站「剧本博物馆」专栏，产出社区剧本目录与角色 |
| `rag/` | 对抓取结果建 BM25 / 向量索引，本地检索角色与规则 |

## 环境

Python 3.12+，**只用标准库**，无需安装依赖。

## 用法

```bash
# 1. 抓百科 → ./data
python -m crawler --out data --images

# 2. 抓 B 站剧本博物馆（可选）
python -m bili_museum list
python -m bili_museum fetch

# 3. 建检索索引（可选）
python -m rag build
python -m rag search "酒鬼 能力"
```

抓完后把这三个文件复制到说书人仓库：

```bash
cp data/index.json data/night_order.json data/jinx.json ../botc-table/data/
```

## 测试

```bash
python -m unittest discover -s tests
```

## 说明

- 请求有节流与本地缓存（`.cache/`），别把 `--delay` 调太小
- `data/` 默认不提交（体积大），只提交上面三个 JSON 到应用仓库
