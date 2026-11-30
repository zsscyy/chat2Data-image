# chat2Data 部署说明

## 目录内容

```text
chat2Data-image/
├── docker-compose.yml
├── chat2Data.env.example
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
└── README.md
```

本仓库只包含 chat2Data 业务服务的 Compose 文件、数据库初始化和环境变量模板。

## 前置条件

先启动基础环境：

```text
MySQL
Redis
etcd
FastDFS tracker
FastDFS storage
```

基础环境创建 Docker 网络：

```text
dev-environment_dev-network
```

## 部署步骤

### 1. 启动基础环境

```bash
cd bite-dev-environment
docker compose up -d dev-mysql dev-redis dev-etcd dev-tracker dev-storage
```

### 2. 初始化数据库

首次启动 MySQL 前，把本仓库的 SQL 文件复制到基础环境：

```bash
cp sql/*.sql ../bite-dev-environment/mysql/sql.d/
```

确保 MySQL 数据目录为空，然后启动 MySQL。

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

### 4. 准备镜像

业务镜像需要从镜像仓库获取，或提前导入：

```bash
docker load -i chat2data-image.tar
```

如果没有推送到镜像仓库，设置：

```bash
export CHAT2DATA_IMAGE=chat2data-image:1.0
```

### 5. 启动业务服务

```bash
docker compose up -d
```

### 6. 验证

```bash
docker compose ps
curl http://127.0.0.1:9000/health
```

浏览器访问：

```text
http://服务器IP:9000/
```

## 说明

- `docker-compose.yml` 只启动 7 个业务服务；
- MySQL、Redis、etcd、FastDFS 由基础环境负责；
- SQL 文件用于复制到基础环境的 `mysql/sql.d`；
- `chat2Data.env` 包含敏感信息，不应提交到 Git。
