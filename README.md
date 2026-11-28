# 社团积分模拟竞拍与成交平台

一个**纯模拟、无现金价值**的社团积分竞拍平台：拍品、钱包、时钟均为本地虚构资料，
不接入任何支付渠道，也不进行真实拍卖。社团成员愿意出到多少积分（限价）只交给
代竞价系统，公开行情、主持台都无法偷看尚未用到的限价。

技术栈：**React 18 + TypeScript（Vite）+ FastAPI + PostgreSQL 18**，
JWT 登录、SQLAlchemy 2.0 ORM、服务端模拟时钟、后台结算扫描、OpenAPI 3.x + Swagger UI。

---

## 1. 业务规则实现

### 委托与接受次序
- 主持人设置拍品**起价、固定增幅、截止时间**（虚拟时钟）。
- 竞拍人可**提交、提高、截止前撤回**最高委托（限价）。
- **一人一品只一份有效委托**：数据库对 `(item, wallet)` 的 ACTIVE 行建部分唯一索引兜底。
- **提价保留原接受序号；撤回后重新报价取新序号**（全局序列 `accept_seq_seq`）。
- 领先排序：**限价降序、接受序号升序**；限价低于起价直接拒绝（HTTP 422，不受理）。

### 领先价（纯函数 `app/pricing.py`，有单测）
- 仅一份有效委托：领先价 = 起价。
- 多份有效委托：领先价 = `min(最高限价, 次高限价 + 固定增幅)`。
- 例：起 100、增 10，甲 180、乙 150 → 甲领先价 **160**；丙晚报 180（同价序号靠后）→ 仍甲领先、价 **180**。

### 资金冻结（钱包口径）
- 每份有效委托**冻结全部最高限价**；跨拍品总冻结不得超过钱包可用积分，否则拒绝。
- 撤回或落选立即释放冻结；成交**只扣成交价**，限价与成交价之差随委托离开 ACTIVE 自动退回。
- 钱包接口实时返回 `balance / frozen_total / available`，前端「我的钱包」展示个人预留。

### 限价隐私
- 行情投影 `services.item_dict` 对非本人委托一律不输出 `max_price`（显示 🔒 隐藏），
  **主持人账号同样看不到他人限价**；本人只能看到自己的限价。

### 模拟时钟与截止结算
- 单例行 `clock_state` 维护只进不退的虚拟时钟，支持主持人快进/暂停。
- 时钟越过截止点时**先结算、再拒新报**：结算器把到期拍品置 `SETTLING`，
  此后任何新报/撤回都返回 409。
- 同品只产生一个成交号（`settlement_attempts` 一条 COMMITTED 台账）；无有效委托则**流拍**。

## 2. 并发与可靠性设计（题目重点）

采用「对拍品及钱包按统一锁序同事务提交」方案（无关交易可并行，冲突重试 + 幂等去重）：

1. **统一锁序**：每个事务固定按 `拍品行 → 该品委托行 → 钱包行（按 id 升序）` 加锁，
   钱包永远是最后获取的锁，不构成等待环；`SET LOCAL lock_timeout` + 可重试错误码（55P03/40001/40P01）自动重试。
2. **幂等键**：所有写操作要求客户端带 `idem_key`，服务端落 `idempotency_records`；
   重复请求（含并发同键）返回首次结果，绝不重复受理、重复扣款；同键不同载荷判 409。
3. **两阶段可恢复结算**：
   - 阶段一（独立事务，PREPARED 台账）：锁拍品与全部有效委托 → 定价 → 标记 FILLED/LOST →
     赢家**扣款一次**、其他人释放冻结。
   - 阶段二（独立事务，COMMITTED）：拍品置 SETTLED/UNSOLD、回写成交信息。
   - 任一阶段崩溃都可重入：PREPARED 已存在则只做收口，**恢复后仍只扣一次**。
4. **乐观版本号**：拍品与委托均带 `version`，旧页面用过期版本提交（提价/撤回/改品）一律 409 拒绝。
5. **失败不报接受**：业务校验失败或事务回滚不留下任何委托/冻结；崩溃注入点（`AUCTION_DEBUG=true`
   时的 `/api/debug/*`）用于演练提交前停滞、结算中断恢复。

## 3. 目录结构

```
110/
├── docker-compose.yml          # 一键启动 db + backend + frontend(nginx)
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── pytest.ini
│   ├── app/
│   │   ├── main.py             # FastAPI 入口、后台结算扫描线程、异常处理
│   │   ├── models.py           # ORM（部分唯一索引、检查约束、回指外键 use_alter）
│   │   ├── services.py         # 统一锁序事务、幂等运行器、两阶段结算、行情投影
│   │   ├── pricing.py          # 定价纯函数
│   │   ├── clock.py            # 服务端模拟时钟
│   │   ├── security.py         # JWT、PBKDF2 密码哈希
│   │   ├── debug_hooks.py      # 停滞/崩溃注入（仅 debug）
│   │   ├── routers/            # auth/clock/items/bids/wallet/debug
│   │   └── seed.py             # 虚构测试账号与示例拍品
│   └── tests/                  # 25 个 pytest 用例
└── frontend/
    ├── Dockerfile + nginx.conf # 静态托管并反代 /api、/docs
    └── src/                    # React+TS：登录/行情/详情/钱包/成交单/主持台
```

## 4. 一键启动（Docker Compose）

```bash
docker compose up --build
```

- 前端（含 API 反代）：http://localhost:8080
- 后端 API：http://localhost:8000
- Swagger UI（OpenAPI 3.x）：http://localhost:8000/docs
- 首次启动自动建表、初始化模拟时钟与种子数据。

## 5. 本地开发启动（无 Docker 时）

前置：本机/容器已提供 PostgreSQL（本工作区为 127.0.0.1:5432，账号 ccdev/ccdev）。

```bash
# 1) 建库
createdb -h 127.0.0.1 -U ccdev auction_dev   # 或用 psql CREATE DATABASE

# 2) 后端
cd backend
python3 -m venv ../.venv
../.venv/bin/pip install -r requirements.txt
AUCTION_DATABASE_URL="postgresql+psycopg2://ccdev:ccdev@127.0.0.1:5432/auction_dev" \
  ../.venv/bin/uvicorn app.main:app --port 8000
# 服务启动即自动建表 + 种子数据；Swagger: http://127.0.0.1:8000/docs

# 3) 前端（新终端）
cd frontend
npm install
npm run dev      # http://127.0.0.1:5173 ，/api 已代理到 8000
```

## 6. 测试账号（虚构，密码见下表）

| 角色 | 用户名 | 密码 | 钱包初始积分 |
| --- | --- | --- | --- |
| 主持人 | `host` | `host123` | 0（主持台钱包） |
| 竞拍人甲 | `alice` | `alice123` | 1000 |
| 竞拍人乙 | `bob` | `bob123` | 1000 |
| 竞拍人丙 | `carol` | `carol123` | 1000 |
| 竞拍人丁 | `dave` | `dave123` | 500 |

## 7. 验证方式

### 自动化测试（25 个用例）

```bash
cd backend
createdb -h 127.0.0.1 -U ccdev auction_test
AUCTION_DATABASE_URL="postgresql+psycopg2://ccdev:ccdev@127.0.0.1:5432/auction_test" \
AUCTION_DEBUG=true ../.venv/bin/python -m pytest tests/
```

覆盖内容：
- `test_pricing.py`：定价口径（一人起价、两人 min 规则、同价序号、排序规则）。
- `test_bids_flow.py`：题目示例端到端、限价隐藏、低于起价拒绝、提价保序号/撤后重报新序号、
  一人一品、流拍、单人按起价成交、跨品冻结上限、全局资金对账。
- `test_concurrency.py`：
  - **余额 300 钱包并发报 180 与 150 → 恰一笔成功，绝不冻结 330**；
  - L1 停在提交前持锁时，同品 L2 必须等待、异品 L3 可并行完成（检查谁可先完成）；
  - 6 线程混合争抢无死锁；同幂等键并发/重放只受理一次；同键异载荷拒绝；
  - 结算两阶段中断恢复且只扣一次、收口崩溃可重入、受理提交前崩溃无残留；
  - 提价余额不足原委托不变、旧页版本号提交被拒、撤回撞截止被拒且只成交一次。

### 手工验证要点
1. 主持人登录 → 主持台创建拍品（起 100、增 10），用主持台快进时钟控制截止。
2. 甲报 180、乙报 150：行情显示领先价 160；换乙/主持人账号确认他人限价显示 🔒。
3. 丙报 180：领先价变 180、领先人仍是甲（同价序号小者）。
4. 丁（500 积分）连报两笔 300+200 后第三笔被 409 拒绝，可用积分归零。
5. 主持台快进越过截止：先结算，再试新报/撤回均 409；成交单同品仅一条，
   赢家只扣成交价，落选者冻结全部释放。
6. 连续双击提交同一表单：前端生成幂等键，重复请求返回同一委托号。

## 8. 实际验证结论（本工作区已执行）

- 后端：`pytest tests/` → **25 passed**（PostgreSQL 18 实库，含多线程并发与崩溃恢复用例）。
- 后端：uvicorn 实启，HTTP 端到端冒烟通过——160→180 定价、限价隐藏、422/409 拒绝、
  截止结算、成交只扣一次、同品一条成交号、Swagger UI 返回 200、OpenAPI 16 个路径。
- 前端：`npm run build`（tsc 严格模式 + Vite）构建成功；Vite dev 联调登录与 API 代理通过。
- Docker/Compose 文件已交付；当前容器未安装 Docker 守护进程，未在本容器内实际执行
  `docker compose up`，仅完成配置与构建文件的静态校验。
