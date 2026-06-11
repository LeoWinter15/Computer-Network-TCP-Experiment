[README.md](https://github.com/user-attachments/files/28833683/README.md)
# Computer-Network-TCP-Experiment

> 从 RDT2.0 到 TCP Reno 的可靠数据传输协议实验

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

---

## 📖 项目简介

本项目是计算机网络课程中**可靠数据传输（Reliable Data Transfer）**的实验代码，涵盖了从基础的停等协议到现代 TCP 拥塞控制算法的完整演进过程。通过逐步迭代实现不同版本的 RDT 协议，深入理解网络协议设计的核心思想。

实验内容遵循经典教材《计算机网络：自顶向下方法》中关于可靠数据传输的原理，从简单的理想信道假设出发，逐步引入比特差错、丢包、流水线等复杂场景，最终实现完整的 TCP Reno 拥塞控制机制。

---

## 🗂️ 项目结构

```
Computer-Network-TCP-Experiment/
├── RDT2.0/                 # 具有比特差错的信道上的可靠传输
│   ├── sender.py           # 发送方：引入差错检测 + ACK/NAK 机制
│   └── receiver.py         # 接收方：反馈 ACK/NAK
├── RDT2.1/                 # ACK/NAK 也可能受损
│   ├── sender.py           # 发送方：引入序列号（0/1）
│   └── receiver.py         # 接收方：通过序列号识别重复分组
├── RDT2.2/                 # 无 NAK 的协议
│   ├── sender.py           # 发送方：使用带编号的 ACK 替代 NAK
│   └── receiver.py         # 接收方：发送 ACK 时附带最后正确接收的分组序号
├── RDT3.0/                 # 具有比特差错和丢包的信道
│   ├── sender.py           # 发送方：引入倒计时定时器（超时重传）
│   └── receiver.py         # 接收方：比特交替协议（停等协议）
├── GBN/                    # Go-Back-N 协议（流水线协议）
│   ├── sender.py           # 发送方：滑动窗口 + 累积确认 + 单个定时器
│   └── receiver.py         # 接收方：丢弃乱序分组，仅发送累积 ACK
├── SR/                     # Selective Repeat 协议
│   ├── sender.py           # 发送方：每个分组独立定时器，仅重传丢失分组
│   └── receiver.py         # 接收方：缓存乱序分组，逐个确认
├── TCP_Tahoe/              # TCP Tahoe 拥塞控制
│   ├── sender.py           # 发送方：慢启动 + 拥塞避免 + 超时后阈值减半
│   └── receiver.py         # 接收方：标准 TCP 接收逻辑
├── TCP_Reno/               # TCP Reno 拥塞控制
│   ├── sender.py           # 发送方：新增快速重传 + 快速恢复机制
│   └── receiver.py         # 接收方：标准 TCP 接收逻辑
├── utils/                  # 公共工具模块
│   ├── packet.py           # 分组/报文段结构定义（含校验和、序列号等）
│   ├── network.py          # 网络层模拟（可配置丢包率、比特差错率）
│   └── logger.py           # 日志记录与可视化工具
├── tests/                  # 测试用例
│   ├── test_rdt.py         # RDT 系列协议单元测试
│   ├── test_gbn_sr.py      # 流水线协议测试
│   └── test_tcp.py         # TCP 拥塞控制测试
└── docs/                   # 实验报告与文档
    ├── report.md           # 实验报告模板
    └── images/             # 实验截图与图表
```

---

## 🚀 快速开始

### 环境要求

- Python 3.8+
- 无需额外依赖（纯标准库实现，部分可视化脚本需 `matplotlib`）

### 安装依赖（可选）

```bash
pip install matplotlib
```

### 运行示例

#### 1. RDT3.0（停等协议）

```bash
cd RDT3.0
# 终端 1：启动接收方
python receiver.py --port 5000 --loss-rate 0.1 --error-rate 0.1

# 终端 2：启动发送方
python sender.py --target localhost:5000 --file test.txt
```

#### 2. GBN（回退 N 步）

```bash
cd GBN
python receiver.py --port 5000 --window-size 4
python sender.py --target localhost:5000 --window-size 4 --file test.txt
```

#### 3. TCP Reno（拥塞控制）

```bash
cd TCP_Reno
python receiver.py --port 5000
python sender.py --target localhost:5000 --file large_file.bin --log cwnd.log
```

### 可视化拥塞窗口变化

```bash
python utils/plot_cwnd.py --log-file TCP_Reno/cwnd.log --output reno_cwnd.png
```

---

## 📚 协议演进路线

| 协议 | 核心特性 | 解决的问题 | 关键机制 |
|------|---------|-----------|---------|
| **RDT 2.0** | 差错检测 + 反馈重传 | 比特差错 | 校验和、ACK/NAK、重传 |
| **RDT 2.1** | 序列号（0/1） | ACK/NAK 受损导致重复 | 序列号、停等协议 |
| **RDT 2.2** | 无 NAK 协议 | 简化反馈机制 | 带编号的 ACK 替代 NAK |
| **RDT 3.0** | 超时重传 | 分组丢失 | 倒计时定时器、比特交替协议 |
| **GBN** | 流水线 + 累积确认 | 停等协议效率低 | 滑动窗口（发送窗口 N，接收窗口 1）|
| **SR** | 选择重传 | GBN 不必要的重传 | 独立定时器、接收方缓存、逐个确认 |
| **TCP Tahoe** | 拥塞控制 | 网络拥塞 | 慢启动、拥塞避免、阈值（ssthresh）|
| **TCP Reno** | 快速恢复 | Tahoe 超时重传效率低 | 快速重传、快速恢复、3 个重复 ACK |

---

## 🔬 实验要点

### RDT 系列协议

1. **RDT 2.0**：在不可靠信道上实现基本的自动重传请求（ARQ），引入校验和检测比特差错，通过 ACK/NAK 反馈实现可靠传输。

2. **RDT 2.1**：处理 ACK/NAK 本身也可能受损的情况，引入 1 比特序列号（0/1）识别重复分组，避免重复交付。

3. **RDT 2.2**：移除 NAK，仅使用带编号的 ACK 实现相同功能，简化协议设计。

4. **RDT 3.0**：引入倒计时定时器处理分组丢失，实现完整的停等协议（比特交替协议）。

### 流水线协议

1. **GBN**：发送方维护大小为 N 的窗口，仅使用一个定时器（对应最早未确认分组），超时后重传窗口内所有已发送未确认分组；接收方仅接收按序分组，丢弃乱序分组。

2. **SR**：发送方为每个已发送未确认分组维护独立定时器，仅重传超时分组；接收方缓存乱序分组，逐个确认，窗口大小需满足 **发送窗口 + 接收窗口 ≤ 2ᵏ**（k 为序列号位数）。

### TCP 拥塞控制

1. **慢启动（Slow Start）**：初始 `cwnd = 1 MSS`，每收到一个 ACK 增加 1 MSS，指数增长直到达到阈值 `ssthresh`。

2. **拥塞避免（Congestion Avoidance）**：`cwnd ≥ ssthresh` 后，每 RTT 增加 1 MSS，线性增长。

3. **快速重传（Fast Retransmit）**：收到 3 个重复 ACK 时，立即重传丢失分组，无需等待超时。

4. **快速恢复（Fast Recovery）**：
   - `ssthresh = cwnd / 2`
   - `cwnd = ssthresh + 3 * MSS`
   - 进入拥塞避免阶段（而非慢启动）

---

## 🧪 测试

运行所有测试用例：

```bash
python -m unittest discover tests/
```

或单独测试某个协议：

```bash
python -m unittest tests.test_rdt.TestRDT3_0
python -m unittest tests.test_gbn_sr.TestGBN
python -m unittest tests.test_tcp.TestTCPReno
```

---

## 📊 实验报告建议

完成实验后，建议记录以下内容：

1. **协议对比表格**：比较各协议的窗口大小、定时器数量、重传策略、缓存需求
2. **信道利用率计算**：对比停等协议与流水线协议的理论信道利用率
3. **拥塞窗口变化图**：绘制 TCP Tahoe 与 Reno 在丢包场景下的 `cwnd` 变化曲线
4. **性能测试**：在不同丢包率（0%、1%、5%、10%）下测试各协议的吞吐量和传输时延

---

## 📝 参考教材

- James F. Kurose, Keith W. Ross. **《计算机网络：自顶向下方法（第7版）》** — 第3章 运输层
- RFC 2581 — TCP Congestion Control
- RFC 2001 — TCP Slow Start, Congestion Avoidance, Fast Retransmit, and Fast Recovery Algorithms

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📄 许可证

本项目采用 [Apache License 2.0](LICENSE) 开源许可证。
