<p align="center">
  <img src="https://img.shields.io/badge/状态-活跃中-brightgreen" alt="状态: 活跃中">
  <img src="https://img.shields.io/badge/许可证-Apache%202.0-blue" alt="许可证: Apache 2.0">
  <img src="https://img.shields.io/badge/版本-0.1.0-orange" alt="版本: 0.1.0">
  <img src="https://img.shields.io/badge/PRs-欢迎-green" alt="PRs 欢迎">
</p>

<h1 align="center">AI 发现网络 (AIDNet)</h1>

<p align="center">
  <b>面向局域网的分布式AI服务发现协议</b>
  <br>
  <i>连接AI能力，创建智能网络</i>
</p>

<p align="center">
  <a href="#-愿景">愿景</a> •
  <a href="#-核心特性">特性</a> •
  <a href="#-快速开始">快速开始</a> •
  <a href="#-架构设计">架构</a> •
  <a href="#-加入我们">加入我们</a> •
  <a href="#-许可证">许可证</a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a3f0a1a-2f97-4041-a7a8-5e1a8f4dbb87" alt="AIDNet 架构图" width="600">
</p>

## 🌟 愿景
**AIDNet 致力于构建一个世界，让每一个AI设备和服务都能在局域网内被轻松发现、连接和编排，将孤立的AI能力转变为协同的智能网络。**

在当前的技术环境中，我们周围遍布着AI能力——从智能摄像头、语音助手到本地部署的大语言模型。然而，这些能力往往孤立存在，无法相互通信或协作。AIDNet 通过提供标准化协议，在局域网内实现AI服务的自动发现和安全调用，从而解决这一问题，实现：

- **零配置发现**跨设备的AI服务
- **标准化能力描述**实现无缝互操作性
- **安全、保护隐私的**本地AI编排
- **去中心化智能**，无需云依赖

## 🎯 使命
创建一个开放、标准化的协议和实现，使得：
1. **自主发现**：AI服务自动宣告其能力并发现对等节点
2. **通用互操作性**：跨平台AI协作的标准化接口
3. **本地优先智能**：保护隐私的AI编排，无需外部依赖
4. **社区驱动的标准**：分布式AI未来的开放治理

## ✨ 核心特性
### 🔍 **零配置发现**
- 使用mDNS/DNS-SD自动服务发现
- 实时服务可用性更新
- 无需手动配置

### 🤖 **丰富的AI能力描述**
- AI服务的标准化元数据模式
- 支持多种AI模态（视觉、语言、音频、多模态）
- 性能指标和资源需求

### 🔌 **安全高效的通信**
- 基于令牌的认证和授权
- 可选的端到端加密
- 为局域网性能优化

### 🌐 **多协议支持**
- RESTful API简单易用
- gRPC支持高性能场景
- WebSocket实现实时通信

### 📦 **多语言SDK支持**
- 一流的Python、JavaScript/TypeScript和Go SDK
- 轻松集成到现有应用
- 全面的文档和示例

## 🚀 快速开始
### 先决条件
- Python 3.9+ 或 Node.js 16+
- 局域网访问权限
- 多播DNS支持（大多数系统默认启用）

### 安装
```bash
# 安装Python SDK
pip install aidnet

# 或从源码安装
git clone https://github.com/aidnet-org/aidnet.git
cd aidnet
pip install -e .
```
### 基础使用

**注册AI服务：**
```python
from aidnet import AIDNetService

# 创建并注册AI服务
service = AIDNetService(
    name="llama-3-8b-service",
    capabilities={
        "type": "llm",
        "models": ["llama-3-8b"],
        "tasks": ["文本生成", "摘要"],
        "languages": ["en", "zh"]
        },

    endpoints={
        "rest": "http://192.168.1.100:8080/api",
        "grpc": "192.168.1.100:50051"
        }
)

# 开始广播服务
await service.start()
```
**发现并使用AI服务：**
```python
from aidnet import AIDNetClient

# 创建发现客户端
client = AIDNetClient()

# 发现可用的AI服务
services = await client.discover(capability_filter={"type": "llm"})
for service in services:
    print(f"发现: {service.name}")
    print(f"能力: {service.capabilities}")

# 使用服务
if "text-generation" in service.capabilities["tasks"]:
    response = await client.invoke(
        service=service,
        task="text-generation",
        input={"prompt": "解释量子计算"},
        parameters={"max_tokens": 100}
    )
    print(f"响应: {response}")
```

## 🏗️ 架构设计
```
AIDNet采用分层架构，实现灵活且标准化的交互：
┌─────────────────────────────────────────────────────────────┐
│                    应用层                                   │
│    AI驱动的应用、智能家居系统、企业解决方案                    │
└─────────────────────────────────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────────┐
│                    协议层                                   │
│   REST/gRPC/WebSocket API • 标准化模式                       │
└─────────────────────────────────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────────┐
│                    发现层                                   │
│  mDNS/DNS-SD • 服务注册 • 健康监控                           │
└─────────────────────────────────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────────┐
│                     网络层                                  │
│    局域网传输 • 安全 • 服务认证                               │
└─────────────────────────────────────────────────────────────┘
```
### 核心组件
1. **服务注册表**：维护可用AI服务的动态目录
2. **发现代理**：监听服务宣告和更新
3. **能力目录**：定义标准化的AI服务描述
4. **安全管理器**：处理认证、授权和加密
5. **协议适配器**：在不同通信协议间转换

## 🎨 AI能力分类体系
AIDNet定义了全面的AI服务分类体系：

| 类别 | 服务类型 | 示例模型 | 典型任务 |
|------|----------|----------|----------|
| **语言** | `_aidnet-llm._tcp` | Llama、GPT、Claude | 文本生成、翻译、摘要 |
| **视觉** | `_aidnet-vision._tcp` | YOLO、CLIP、DALL-E | 物体检测、图像分类、生成 |
| **音频** | `_aidnet-audio._tcp` | Whisper、VITS、WaveNet | 语音识别、语音合成、音频分类 |
| **多模态** | `_aidnet-multimodal._tcp` | Flamingo、GPT-4V | 图像描述、视频理解 |
| **嵌入** | `_aidnet-embedding._tcp` | BERT、Sentence-BERT | 文本嵌入、相似性搜索 |

## 🌍 应用场景
### 智能家居智能
```yaml

场景：家庭安全自动化
摄像头检测到运动 → 宣告"物体检测"能力
LLM服务分析描述 → 提供上下文理解
智能音箱接收警报 → 宣告"TTS"能力
整个链条自动执行，无需云依赖
```
### 企业AI网格
```yaml
场景：跨部门AI资源共享
数据科学：分析模型
工程：代码生成工具
设计：图像生成服务
所有服务在整个组织内可发现和使用
```
### 边缘计算联邦
```yaml
场景：分布式AI推理
多个具有专用模型的边缘设备
基于能力自动负载均衡
复杂任务的协同处理
降低延迟和带宽使用
```
## 🏁 开发者入门
### 项目结构
```
aidnet/
├── core/                    # 核心协议实现
│   ├── discovery/          # mDNS/DNS-SD 发现
│   ├── protocol/           # AIDNet 协议消息
│   ├── security/           # 认证和加密
│   └── registry/          # 服务注册表
├── sdks/                   # 客户端SDK
│   ├── python/             # Python SDK
│   ├── javascript/         # TypeScript/JavaScript SDK
│   └── go/                 # Go SDK
├── adapters/               # 协议适配器
│   ├── rest/               # REST 适配器
│   ├── grpc/               # gRPC 适配器
│   └── websocket/          # WebSocket 适配器
├── examples/               # 示例实现
├── docs/                   # 文档
└── tests/                  # 测试套件
```

### 开发环境设置
```bash
# 克隆仓库
git clone https://github.com/aidnet-org/aidnet.git

cd aidnet

# 设置Python环境
python -m venv venv

source venv/bin/activate  # Windows: venv\Scripts\activate

# 安装开发依赖
pip install -e ".[dev]"

# 运行测试
pytest tests/

# 启动开发服务器
python -m aidnet.core.server
```

## 🤝 加入我们
AIDNet不仅是软件，更是一个社区和标准。我们欢迎各种形式的贡献：

### 贡献方式
- **代码开发**：实现功能、修复错误、编写测试
- **文档**：改进指南、编写教程、翻译内容
- **协议设计**：帮助设计和标准化AIDNet协议
- **社区建设**：分享用例、帮助其他用户、撰写博客
- **测试与反馈**：在您的环境中测试、报告问题、提出改进建议

### 开发流程
1. 查看开放的[问题](https://github.com/aidnet-org/aidnet/issues)或开启[讨论](https://github.com/aidnet-org/aidnet/discussions)
2. Fork仓库并创建功能分支
3. 进行更改并包含测试和文档
4. 提交清晰的Pull Request
5. 参与代码审查并处理反馈

### 沟通渠道
- **GitHub讨论**：用于问题、想法和社区讨论
- **GitHub问题**：用于错误报告和功能请求
- **文档**：全面的指南和API参考
- **社区会议**：每月视频会议（日程在讨论中公布）

## 📈 发展路线

### 第一阶段：核心协议 (2024年第一季度)
- [x] 基础mDNS服务发现
- [x] AI能力描述模式
- [ ] Python SDK 1.0
- [ ] 安全基础
- [ ] 全面的文档

### 第二阶段：生态成长 (2024年第二至三季度)
- [ ] JavaScript/TypeScript SDK
- [ ] Go SDK
- [ ] Web管理界面
- [ ] 可扩展的插件系统
- [ ] 性能优化

### 第三阶段：生产就绪 (2024年第四季度)
- [ ] 企业功能（RBAC、审计）
- [ ] 高可用集群
- [ ] 高级路由和负载均衡
- [ ] 正式协议规范
- [ ] 认证计划

### 第四阶段：标准化 (2025年)
- [ ] IETF/ISO标准化提案
- [ ] 多语言参考实现
- [ ] 供应商认证计划
- [ ] 全球社区采用

## 📄 许可证

版权所有 2024 AIDNet贡献者

根据Apache许可证2.0版（"许可证"）授权；
除非遵守许可证，否则您不得使用此文件。
您可以在以下位置获取许可证副本：

    http://www.apache.org/licenses/LICENSE-2.0

除非适用法律要求或书面同意，否则按"原样"分发软件，
没有任何明示或暗示的担保或条件。
请参阅许可证了解特定语言的权限和限制。

## 🙏 致谢

AIDNet站在巨人的肩膀上：

- **mDNS/DNS-SD**先驱，实现零配置网络
- **Apache软件基金会**，提供许可和治理模型
- **CNCF项目**，为云原生架构提供灵感
- **OpenAI、Anthropic和开源AI社区**，推动AI能力发展
- **早期贡献者和采用者**，相信去中心化AI的未来

## 🔗 链接

- **官方网站**：https://aidnet.org (即将上线)
- **文档**：https://docs.aidnet.org
- **GitHub**：https://github.com/aidnet-org/aidnet
- **讨论**：https://github.com/aidnet-org/aidnet/discussions
- **问题**：https://github.com/aidnet-org/aidnet/issues

---

<p align="center">
  <i>"网络就是计算机。计算机是智能的。让我们连接它们。"</i>
  <br>
  <b>加入我们，共同构建去中心化AI的未来。</b>
</p>
