# 🚀 TLSY-Infra: 基于纯 Docker 的全栈可观测性架构

> 本项目在 openEuler (信创环境) 下，**脱离 Kubernetes**，纯手工利用 Docker Compose 构建了集**指标监控 (Metrics)**、**日志采集 (Logs)**、**内核级网络可观测 (Traces/eBPF)** 于一体的全栈可观测性平台。

## 📐 架构总览

*   **🖥️ 22 号机 (核心处理与展示节点 - 9G/8核)**
    *   **Zabbix**: 基础硬件与系统指标监控。
    *   **ELK (Elasticsearch + Logstash + Kibana)**: 集中式日志结构化清洗与检索。
    *   **DeepFlow (Server/ClickHouse/MySQL/Grafana)**: 网络流聚合计算与可视化展示。
    *   **Ansible**: 自动化运维控制端。
*   **🖥️ 33 号机 (数据采集与缓冲节点 - 6G/4核)**
    *   **Kafka (KRaft 模式)**: 日志数据缓冲（削峰填谷）。
    *   **Filebeat**: 系统日志轻量级采集。
    *   **DeepFlow Agent**: 基于 eBPF 的零侵入网络探针。

---

## 📂 目录结构说明

```text
TLSY-Infra/
├── 01-Monitor-Zabbix/           # 指标监控组件编排
├── 02-Logs-ELK/                 # 日志链路 (ES, Logstash, Kibana)
├── 03-Observability-DeepFlow/   # 网络可观测 (DeepFlow 控制端)
├── 04-Node33-Kafka/             # 33号机专属 (Kafka, Filebeat, Agent 配置)
└── ansible/                     # 自动化初始化剧本 (批量换源、装 Docker)
🚀 快速开始
前置要求
系统: openEuler 24.03 (或兼容的 Linux 系统)

环境: Docker Engine 20.10+ / Docker Compose v2+

网络: 两台机器需在同一局域网，防火墙需放行相关端口（见下文）

1. 部署 22 号机 (核心端)
请确保在 /root/TLSY-Infra 目录下按需启动各个组件：

bash
# 启动 Zabbix
cd 01-Monitor-Zabbix && docker compose up -d

# 启动 ELK
cd ../02-Logs-ELK && docker compose up -d

# 启动 DeepFlow 主控端
cd ../03-Observability-DeepFlow && docker compose -f docker-compose.yaml up -d
2. 部署 33 号机 (采集端)
将 04-Node33-Kafka 目录下的配置拷贝到 33 号机，并启动：

bash
# 在 33 号机上执行
cd 04-Node33-Kafka

# 修改 docker-compose.yml 中的 KAFKA_CFG_ADVERTISED_LISTENERS，确保 IP 为 33 号机真实 IP
docker compose up -d
3. 配置 Ansible 自动化 (可选)
修改 ansible/inventory.ini 中的目标机器 IP，然后执行剧本：

bash
cd ansible
ansible-playbook -i inventory.ini init_33_docker.yml
⚠️ 避坑与配置指南 (SRE 排障实录)
在部署过程中，我们踩平了以下常见的生产级坑点，供参考：

Elasticsearch 权限与内核参数:

必须修改宿主机内核参数：sysctl -w vm.max_map_count=262144。

挂载 es-data 时，必须赋予 chown -R 1000:1000 权限，否则容器无法写入。

DeepFlow eBPF 探针加载失败:

如果在 Docker 中挂载 /sys/kernel/debug 为只读 (:ro)，eBPF 探针将无法写入内核，导致采集不到任何流数据。

修复: 挂载时务必去掉 :ro。

Grafana 插件 Bug 与只读限制:

DeepFlow 官方拓扑插件在非 K8s 环境下存在时间变量解析 Bug，导致 No Data。

对策: 在 03-Observability-DeepFlow 中，可改用原生 ClickHouse 数据源，直接编写 SQL 绕过插件获取真实数据。

端口冲突问题:

Zabbix Web 默认 8080 被占用，已改映射为宿主机 7766。

Grafana 占用宿主机 3000。

Kafka 跨节点通信:

33 号机的 Kafka 必须设置 KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://192.168.148.33:9092，否则 22 号机的 Logstash 会无法连接。

📊 核心端口清单
服务	端口	说明
Zabbix Web	7766	前端访问入口
Zabbix Server	10051	服务端监听
Zabbix Agent	10050	探针监听
Elasticsearch	9200	日志存储
Kibana	5601	日志展示
Kafka	9092	消息队列
DeepFlow Grafana	3000	网络流展示
DeepFlow Server	30035	gRPC 控制面
DeepFlow Ingester	30033	数据面上报

Created by TLSY-LL. 专注于底层网络、信创系统与可观测性探索。