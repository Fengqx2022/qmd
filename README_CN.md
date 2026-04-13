# QMD 云端版 - 支持云端 API 的 Markdown 知识库搜索引擎

> Fork 自 [tobi/qmd](https://github.com/tobi/qmd)，添加了云端 LLM API 支持，无需本地 GPU 即可使用！

## 这是什么？

QMD 是一个本地知识库搜索引擎，可以索引你的 Markdown 笔记、文档、会议记录等，然后通过关键词或自然语言进行检索。

**这个 Fork 版本的特色**：
- **无需 GPU** - 使用云端 API 替代本地模型
- **Embedding 免费** - 使用 SiliconFlow 的免费 Embedding 服务
- **Rerank 免费** - 使用 SiliconFlow 的免费 Rerank 服务
- **混合配置** - 支持本地模型和云端 API 混合使用

## 功能对比

| 功能 | 原版 QMD | 本 Fork |
|------|----------|---------|
| BM25 全文搜索 | ✅ 本地 | ✅ 本地 |
| 向量语义搜索 | 需要本地 GPU | ✅ 云端 API |
| LLM Rerank | 需要本地 GPU | ✅ 云端 API |
| Query Expansion | 需要本地 GPU | ✅ 云端 API |
| 运行环境 | 需要 GPU | 无需 GPU |

## 快速开始

### 安装

```bash
# 克隆仓库
git clone https://github.com/Fengqx2022/qmd.git
cd qmd
git checkout feature/cloud-llm

# 安装依赖
npm install

# 构建
npm run build

# 全局安装
npm link
```

### 配置

创建配置文件 `~/.config/qmd/index.yml`：

```yaml
collections:
  wiki:
    path: /path/to/your/wiki
    context: "知识库文档"

providers:
  embed:
    preset: siliconflow
    apiKey: ${SILICONFLOW_API_KEY}
    model: BAAI/bge-m3
  
  rerank:
    preset: siliconflow
    apiKey: ${SILICONFLOW_API_KEY}
    model: BAAI/bge-reranker-v2-m3
  
  generate:
    preset: 移动云  # 或其他支持 Chat Completion 的 API
    apiKey: ${YOUR_API_KEY}
    model: your-model-name
```

### 使用

```bash
# 设置代理（如果需要）
export https_proxy=http://your-proxy:port
export http_proxy=http://your-proxy:port

# 添加 collection
qmd collection add /path/to/your/docs --name mydocs

# 生成向量索引
qmd embed mydocs

# 搜索
qmd query "你的问题"
```

## 支持的云端 API

### Embedding (免费)

| 提供商 | 模型 | 维度 | 费用 |
|--------|------|------|------|
| SiliconFlow | BAAI/bge-m3 | 1024 | 免费 |
| SiliconFlow | BAAI/bge-large-zh-v1.5 | 1024 | 免费 |

### Rerank (免费)

| 提供商 | 模型 | 费用 |
|--------|------|------|
| SiliconFlow | BAAI/bge-reranker-v2-m3 | 免费 |

### Query Expansion (LLM)

支持任何兼容 OpenAI API 格式的服务：
- 移动云 Coding
- 硅基流动
- OpenAI
- 其他 OpenAI 兼容 API

## 架构

```
                    ┌─────────────────┐
                    │   用户查询       │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Query Expansion │  ← 云端 LLM
                    │   (生成同义词)   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼────┐  ┌─────▼─────┐  ┌────▼────┐
     │  BM25 搜索  │  │ 向量搜索  │  │  ...    │
     │   (本地)    │  │  (云端)   │  │         │
     └────────┬────┘  └─────┬─────┘  └────┬────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
                    ┌────────▼────────┐
                    │    Rerank       │  ← 云端 API
                    │   (重排序)       │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    返回结果      │
                    └─────────────────┘
```

## 为什么做这个 Fork？

原版 QMD 需要本地运行 LLM 模型，对硬件有要求：
- 需要 GPU（至少 8GB 显存）
- 需要下载模型文件（几 GB）
- CPU 运行很慢

这个 Fork 版本解决了这些问题：
- **无硬件门槛** - 任何电脑都能用
- **免费使用** - SiliconFlow 的 Embedding 和 Rerank 完全免费
- **快速** - 云端 API 响应快，不占用本地资源
- **灵活** - 支持混合配置，可以本地 + 云端搭配使用

## 实测性能

在我的知识库上测试（484 篇文档，870 个 chunks）：

| 操作 | 耗时 |
|------|------|
| 生成索引 | 14 秒 |
| 单次查询 | 1-3 秒 |

查询流程耗时分解：
- Query Expansion: 2-15 秒（取决于 LLM）
- Embedding: ~250ms
- Rerank: ~900ms

## 致谢

- 原项目 [tobi/qmd](https://github.com/tobi/qmd) - 优秀的知识库搜索引擎
- [SiliconFlow](https://siliconflow.cn/) - 提供免费的 Embedding 和 Rerank API
- [BAAI](https://github.com/FlagOpen) - bge 系列开源模型

## License

MIT (与原项目一致)
