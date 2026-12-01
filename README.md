# 应急智慧仓储系统 · IoT Warehouse

面向应急物资仓库的本科毕业设计。系统使用 ESP32-S3 采集仓内环境数据，通过 MQTT 接入 Spring Boot 后端，将 RFID 出入库、库存预警和设备管理集中到 Web 管理端与微信小程序。

**技术栈**：Java 17 · Spring Boot 3.5 · MyBatis · MySQL 8 · MQTT / Eclipse Paho · Vue 2 · Element UI · ECharts · 微信小程序 · ESP32-S3 / PlatformIO

## 核心功能

| 场景 | 系统实现 |
| --- | --- |
| 环境监测 | 设备上报传感器数据，后端提供最新值、历史记录和时间范围查询。Web 端支持趋势分析与大屏展示。 |
| 设备联动 | 管理端配置告警阈值、切换模式或下发控制指令，后端通过 MQTT 转发至设备。 |
| RFID 出入库 | 为物资预登记写卡，接收设备的刷卡事件，根据物资状态更新库存明细并生成出入库流水。 |
| 库存预警 | 按库存规则发现不足和积压，通过事件和定时任务扫描，支持告警更新、恢复和人工处理。 |
| 日常管理 | 管理物资分类、档案和库位，查看库存汇总、告警和出入库趋势。后端使用 JWT 校验登录状态，并对设备操作进行权限检查。 |

## 系统架构

```mermaid
flowchart LR
    Device["ESP32-S3 · 传感器 / RFID"]
    Broker["MQTT Broker"]
    API["Spring Boot · REST API"]
    DB[("MySQL")]
    Cache["传感器实时缓存"]
    Web["Vue Web 管理端"]
    Mobile["微信小程序"]

    Device -->|"上报数据与事件"| Broker
    Broker -->|"device/+/data"| API
    API -->|"device/{deviceId}/cmd"| Broker
    Broker -->|"控制与阈值配置"| Device
    Web --> API
    Mobile --> API
    API --> DB
    API --> Cache
```

## 后端实现

- **最新值与历史数据**：`MqttListener` 接收设备上报，`SensorRealtimeCache` 保存最新读数。历史写库根据读数变化和最小写入间隔判断，查询最新值和查询历史记录走各自的数据来源。
- **RFID 状态流转**：`RfidWriteCache` 保存写卡预登记信息。后端收到 RFID 事件后关联物资，处理库存状态并记录操作流水。
- **库存告警**：`StockAlarmScanner` 负责定时检查，Spring 事件触发相关库存检查。`WmsStockItemServiceImpl` 执行库存统计和告警状态更新。

## 目录结构

```text
iot-warehouse/
├── backend/                 # Spring Boot API、MyBatis Mapper、MQTT 接入
├── frontend/                # Vue Web 管理端、数据大屏、Nginx 配置
├── miniapp/                 # 微信小程序
├── hardware/                # ESP32-S3 固件与 PlatformIO 配置
├── docker-compose.lite.yml  # MySQL、后端 JAR 和 Web 静态站点
└── init.sql                 # MySQL 初始化脚本
```

后端入口可从 [MQTT 监听器](backend/src/main/java/com/hstk/iot_warehouse/component/MqttListener.java) 和 [库存告警扫描器](backend/src/main/java/com/hstk/iot_warehouse/component/StockAlarmScanner.java) 开始阅读。

## 本地运行

完整的 Docker 部署、本地开发及排错步骤见 [部署指南](DEPLOYMENT.md)。

### 1. 准备环境

- 使用 JDK 17、Maven、Node.js 18 和 Docker Compose。
- 仓库附带的 `init.sql` 只初始化表结构。首次登录前，请在本地数据库的 `sys_user` 表创建测试账号。当前登录逻辑直接比较密码，演示服务应部署在本机或隔离环境。
- 准备一个后端容器可访问的 MQTT Broker。在 `backend/src/main/resources/application.yml` 中设置 `mqtt.broker.url`，并让固件连接同一 Broker。当前 Compose 文件包含 MySQL、后端和 Nginx，Broker 需单独启动。
- 将根目录的 `.env.example` 复制为 `.env`，设置 `DB_URL`、`DB_USERNAME`、`DB_PASSWORD` 和 `JWT_SECRET`。容器中的 JDBC 地址应使用 Compose 服务名 `mysql`，数据库名称与 Compose 的 `MYSQL_DATABASE` 一致。使用图片上传时还需配置 `OSS_ENDPOINT`、`OSS_ACCESS_KEY_ID`、`OSS_ACCESS_KEY_SECRET` 和 `OSS_BUCKET_NAME`。

### 2. 构建并启动 Web 和后端

在仓库根目录执行。Compose 使用预构建产物，部署前先生成 JAR 和 Web 静态文件。

```bash
(cd backend && mvn -DskipTests package)
cp backend/target/iot_warehouse-0.0.1-SNAPSHOT.jar backend/app.jar
(cd frontend && npm ci && VUE_APP_API_BASE_URL=/api npm run build)
docker compose -f docker-compose.lite.yml up -d
```

Web 入口为 `http://localhost`，后端映射至 `http://localhost:8080`。Nginx 将 Web 的 `/api/` 请求转发到后端。MySQL 在首次初始化空数据卷时执行 `init.sql`。

### 3. 接入小程序与硬件

- **小程序**：用微信开发者工具导入 `miniapp/`，选择自己的 AppID，在 `miniprogram/util/config.js` 配置可访问的 API 地址，按 `miniprogram/package.json` 安装依赖后构建 npm。
- **硬件**：用 PlatformIO 打开 `hardware/`，选择 `esp32-s3-n16r8` 环境。按 [部署指南](DEPLOYMENT.md#7-硬件端接入说明) 准备本地固件配置，根据实际连线和串口调整并烧录。可先用 MQTT 客户端查看设备上报，再到管理端验证读数和告警。

## 常用接口

以下为直接访问后端时的路径。业务接口需要先登录。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| POST | `/login` | 账号登录 |
| GET | `/devices` | 查询设备 |
| POST | `/devices/{deviceId}/cmd` | 下发设备指令 |
| GET | `/sensor-data/latest` | 查询最新传感器数据 |
| POST | `/stock/prepare-write` | RFID 写卡预登记 |
| GET | `/stock/summary` | 查看库存汇总 |
| PUT | `/alarms/{alarmId}/resolve` | 处理告警 |
| GET | `/stats/dashboard` | 获取看板统计 |

## 数据模型

MySQL 包含 12 张业务表。物联网侧保存设备、设备授权、阈值配置、传感器历史、开关控制日志和告警。仓储侧保存物资分类、物资档案、库位、RFID 实物库存及出入库流水，系统用户独立存储。
