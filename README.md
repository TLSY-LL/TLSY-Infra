# 🚀 TLSY-Infra: 基于纯 Docker 的全栈可观测性架构

本项目在 openEuler 信创系统下，**不依赖任何 Kubernetes 集群**，纯手工利用 Docker Compose 构建了集**日志采集**、**指标监控**、**内核级网络可观测性**于一体的全栈可观测性平台。

## 🏗️ 架构拓扑

*   **22号机 (核心处理与展示节点)**
    *   **Zabbix**: 基础设施指标监控。
    *   **ELK (Elasticsearch + Logstash + Kibana)**: 集中式日志清洗与检索。
    *   **DeepFlow (Server/MySQL/ClickHouse/Grafana)**: 网络流聚合与可视化展示。
*   **33号机 (数据采集与缓冲节点)**
    *   **Kafka**: 日志数据缓冲（削峰填谷）。
    *   **Filebeat**: 系统日志采集。
    *   **DeepFlow Agent**: eBPF 零侵入探针。

## 🛠️ 核心技术落地与排错实录

*   **eBPF 与 DeepFlow 深度排障**：
    *   解决纯 Docker 环境下 Cilium/Hubble 的依赖问题，转向 DeepFlow 的 eBPF 数据面。
    *   修复容器内 `:ro` 只读挂载导致 eBPF 探针无法写入内核 `debugfs` 的致命问题。
    *   清理 MySQL 数据库中残存的“幽灵 IP”缓存，恢复 Agent 与 Server 的 gRPC 通信。
*   **分布式日志采集**：
    *   部署 Kafka 并采用 KRaft 模式（省去 Zookeeper 依赖，节约 6G 内存节点的资源）。
    *   使用 Logstash 编写 Grok 正则，将非结构化的裸文本清洗为带 `level`、`hostname` 的结构化 JSON。
*   **Ansible 自动化交付**：
    *   编写 Playbook 跨节点批量初始化系统源、安装 Docker 及配置加速器。

## 📂 目录结构说明

*   `01-Monitor-Zabbix/`: 监控组件编排。
*   `02-Logs-ELK/`: 日志链路与清洗规则。
*   `03-Observability-DeepFlow/`: DeepFlow 核心配置文件。
*   `04-Node33-Kafka/`: 33号机专属的数据采集与缓冲配置。
*   `ansible/`: 自动化初始化剧本。

