# chat2Data 部署说明

## 目录内容

```text
chat2Data-image/
├── docker-compose.yml
├── chat2Data.env.example
├── chat2DataT.conf
├── sql/
│   ├── 00_createdb.sql
│   ├── 10_userEntity.sql
│   ├── 20_sessionEntity.sql
│   ├── 30_fileInfoEntity.sql
│   ├── 40_chatSessionEntity.sql
│   ├── 50_worksheetEntity.sql
│   ├── 60_chatSession_foreign_key.sql
│   ├── 61_worksheet_foreign_key.sql
│   └── 90_rename_worksheet_table_name.sql
├── README.md
└── .gitignore
```

本仓库只包含 chat2Data 业务服务的 Compose 文件、数据库初始化和环境变量模板，不包含源码、镜像和数据库数据。

## 业务镜像

```text
ghcr.io/zsscyy/chat2data-image:1.0
```

该镜像已公开，可以直接拉取：

```bash
docker pull ghcr.io/zsscyy/chat2data-image:1.0
```

## 前置条件

基础环境需要提供：

```text
MySQL
Redis
etcd
FastDFS tracker
FastDFS storage
```

基础环境仓库：

```bash
# Gitee
git clone https://gitee.com/s-chengyuan/dev-environment.git

# 或 GitHub
git clone https://github.com/zsscyy/dev-environment.git

cd dev-environment
```

基础环境会创建 Docker 网络：

```text
dev-environment_dev-network
```

## 部署步骤

### 1. 初始化数据库

首次启动 MySQL 前，把本仓库的 SQL 复制到基础环境：

```bash
cp sql/*.sql ../bite-dev-environment/mysql/sql.d/
```

确保 MySQL 数据目录为空，然后启动 MySQL。

### 2. 启动基础服务

```bash
cd ../bite-dev-environment
docker compose up -d dev-mysql dev-redis dev-etcd dev-tracker dev-storage
```

### 3. 准备环境变量

```bash
cp chat2Data.env.example chat2Data.env
```

填写：

```text
MYSQL_PASSWD
REDIS_PASSWD
MAIL_PASSWORD
deepseek_apikey
```

### 4. 启动业务服务

```bash
docker compose up -d
```

### 5. 验证

```bash
docker compose ps
curl http://127.0.0.1:9000/health
```

浏览器访问：

```text
http://服务器IP:9000/
```

## 已完成的验证

已在干净环境中验证：

- MySQL 自动创建数据库和 5 张业务表；
- 7 个业务服务启动成功；
- 用户注册、登录成功；
- DeepSeek AI 流式对话成功。

## 可选：本地 Ollama

当前业务 Compose 不包含 Ollama，默认只使用 DeepSeek API。

如果需要本地模型，可以单独部署 Ollama，然后修改 `chat2DataT.conf` 中的：

```text
--ollama_model_name=
--ollama_endpoint=
```

## 说明

- `docker-compose.yml` 只启动 7 个业务服务；
- MySQL、Redis、etcd、FastDFS 由基础环境负责；
- SQL 文件用于复制到基础环境的 `mysql/sql.d`；
- `chat2Data.env` 包含敏感信息，不应提交到 Git。
