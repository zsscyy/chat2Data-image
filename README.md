# chat2Data 閮ㄧ讲璇存槑

## 鐩綍鍐呭

```text
chat2Data-image/
鈹溾攢鈹€ docker-compose.yml
鈹溾攢鈹€ chat2Data.env.example
鈹溾攢鈹€ sql/
鈹?  鈹溾攢鈹€ 00_createdb.sql
鈹?  鈹溾攢鈹€ 10_userEntity.sql
鈹?  鈹溾攢鈹€ 20_sessionEntity.sql
鈹?  鈹溾攢鈹€ 30_fileInfoEntity.sql
鈹?  鈹溾攢鈹€ 40_chatSessionEntity.sql
鈹?  鈹溾攢鈹€ 50_worksheetEntity.sql
鈹?  鈹溾攢鈹€ 60_chatSession_foreign_key.sql
鈹?  鈹溾攢鈹€ 61_worksheet_foreign_key.sql
鈹?  鈹斺攢鈹€ 90_rename_worksheet_table_name.sql
鈹斺攢鈹€ README.md
```

鏈粨搴撳彧鍖呭惈 chat2Data 涓氬姟鏈嶅姟鐨?Compose 鏂囦欢銆佹暟鎹簱鍒濆鍖栧拰鐜鍙橀噺妯℃澘銆?
## 鍓嶇疆鏉′欢

鍏堝惎鍔ㄥ熀纭€鐜锛?
```text
MySQL
Redis
etcd
FastDFS tracker
FastDFS storage
```

鍩虹鐜鍒涘缓 Docker 缃戠粶锛?
```text
dev-environment_dev-network
```

## 閮ㄧ讲姝ラ

### 1. 鍚姩鍩虹鐜

```bash
cd bite-dev-environment
docker compose up -d dev-mysql dev-redis dev-etcd dev-tracker dev-storage
```

### 2. 鍒濆鍖栨暟鎹簱

棣栨鍚姩 MySQL 鍓嶏紝鎶婃湰浠撳簱鐨?SQL 鏂囦欢澶嶅埗鍒板熀纭€鐜锛?
```bash
cp sql/*.sql ../bite-dev-environment/mysql/sql.d/
```

纭繚 MySQL 鏁版嵁鐩綍涓虹┖锛岀劧鍚庡惎鍔?MySQL銆?
### 3. 鍑嗗鐜鍙橀噺

```bash
cp chat2Data.env.example chat2Data.env
```

濉啓锛?
```text
MYSQL_PASSWD
REDIS_PASSWD
MAIL_PASSWORD
deepseek_apikey
```

### 4. 鍑嗗闀滃儚

涓氬姟闀滃儚闇€瑕佷粠闀滃儚浠撳簱鑾峰彇锛屾垨鎻愬墠瀵煎叆锛?
```bash
docker load -i chat2data-image.tar
```

濡傛灉娌℃湁鎺ㄩ€佸埌闀滃儚浠撳簱锛岃缃細

```bash
export CHAT2DATA_IMAGE=chat2data-image:1.0
```

### 5. 鍚姩涓氬姟鏈嶅姟

```bash
docker compose up -d
```

### 6. 楠岃瘉

```bash
docker compose ps
curl http://127.0.0.1:9000/health
```

娴忚鍣ㄨ闂細

```text
http://鏈嶅姟鍣↖P:9000/
```

## 璇存槑

- `docker-compose.yml` 鍙惎鍔?7 涓笟鍔℃湇鍔★紱
- MySQL銆丷edis銆乪tcd銆丗astDFS 鐢卞熀纭€鐜璐熻矗锛?- SQL 鏂囦欢鐢ㄤ簬澶嶅埗鍒板熀纭€鐜鐨?`mysql/sql.d`锛?- `chat2Data.env` 鍖呭惈鏁忔劅淇℃伅锛屼笉搴旀彁浜ゅ埌 Git銆?