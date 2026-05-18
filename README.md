<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status: Active">
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License: Apache 2.0">
  <img src="https://img.shields.io/badge/Version-0.1.0-orange" alt="Version: 0.1.0">
  <img src="https://img.shields.io/badge/PRs-Welcome-green" alt="PRs Welcome">
</p>

<h1 align="center">AI Discovery Network (AIDNet)</h1>

<p align="center">
  <b>The Decentralized AI Service Discovery Protocol for Local Networks</b>
  <br>
  <i>Connecting AI Capabilities, Creating Intelligent Networks</i>
</p>

<p align="center">
  <a href="#-vision">Vision</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-involved">Get Involved</a> •
  <a href="#-license">License</a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a3f0a1a-2f97-4041-a7a8-5e1a8f4dbb87" alt="AIDNet Architecture Diagram" width="600">
</p>

## 🌟 Vision

**AIDNet envisions a world where every AI device and service can be effortlessly discovered, connected, and orchestrated within local networks, transforming isolated AI capabilities into collaborative intelligence networks.**

In today's landscape, we're surrounded by AI capabilities—from smart cameras and voice assistants to locally hosted large language models. Yet, these capabilities exist in silos, unable to communicate or collaborate. AIDNet solves this by providing a standardized protocol for automatic discovery and secure invocation of AI services within local networks, enabling:

- **Zero-configuration discovery** of AI services across devices
- **Standardized capability descriptions** for seamless interoperability
- **Secure, privacy-preserving** local AI orchestration
- **Decentralized intelligence** without cloud dependency

## 🎯 Mission

To create an open, standardized protocol and implementation that enables:
1. **Autonomous Discovery**: AI services automatically announce their capabilities and discover peers
2. **Universal Interoperability**: Standardized interfaces for cross-platform AI collaboration
3. **Local-First Intelligence**: Privacy-preserving AI orchestration without external dependencies
4. **Community-Driven Standards**: Open governance for the future of distributed AI

## ✨ Key Features

### 🔍 **Zero-Configuration Discovery**
- Automatic service discovery using mDNS/DNS-SD
- Real-time service availability updates
- No manual configuration required

### 🤖 **Rich AI Capability Description**
- Standardized metadata schema for AI services
- Support for various AI modalities (vision, language, audio, multimodal)
- Performance metrics and resource requirements

### 🔌 **Secure & Efficient Communication**
- Token-based authentication and authorization
- Optional end-to-end encryption
- Optimized for local network performance

### 🌐 **Multi-Protocol Support**
- RESTful APIs for simplicity
- gRPC for high-performance scenarios
- WebSocket for real-time communication

### 📦 **Polyglot SDK Support**
- First-class Python, JavaScript/TypeScript, and Go SDKs
- Easy integration with existing applications
- Comprehensive documentation and examples

## 🚀 Quick Start

### Prerequisites
- Python 3.9+ or Node.js 16+
- Local network access
- Multicast DNS support (enabled by default on most systems)

### Installation
```bash
# Install Python SDK
pip install aidnet

# Or install from source
git clone https://github.com/aidnet-org/aidnet.git

cd aidnet

pip install -e .
```
### Basic Usage

**Register an AI Service:**
```python
from aidnet import AIDNetService

Create and register an AI service
service = AIDNetService(
    name="llama-3-8b-service",
    capabilities={
        "type": "llm",
        "models": ["llama-3-8b"],
        "tasks": ["text-generation", "summarization"],
        "languages": ["en", "zh"]
        },

    endpoints={
        "rest": "http://192.168.1.100:8080/api",
        "grpc": "192.168.1.100:50051"
        }
)

Start advertising the service
await service.start()
```
**Discover and Use AI Services:**
```python
from aidnet import AIDNetClient

# Create a discovery client
client = AIDNetClient()

# Discover available AI services
services = await client.discover(capability_filter={"type": "llm"})
for service in services:
    print(f"Found: {service.name}")
    print(f"Capabilities: {service.capabilities}")

# Use the service
if "text-generation" in service.capabilities["tasks"]:
    response = await client.invoke(
        service=service,
        task="text-generation",
        input={"prompt": "Explain quantum computing"},
        parameters={"max_tokens": 100}
    )
    print(f"Response: {response}")
```
## 🏗️ Architecture
```
AIDNet follows a layered architecture that enables flexible yet standardized interactions:
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
│  AI-powered apps, Smart home systems, Enterprise solutions  │
└─────────────────────────────────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────────┐
│                      Protocol Layer                         │
│  REST / gRPC / WebSocket APIs • Standardized schemas        │
└─────────────────────────────────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────────┐
│                   Discovery Layer                           │
│  mDNS/DNS-SD • Service registry • Health monitoring         │
└─────────────────────────────────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────────┐
│                    Network Layer                            │
│  Local network transport • Security • Service authentication│
└─────────────────────────────────────────────────────────────┘
```
### Core Components
1. **Service Registry**: Maintains a dynamic directory of available AI services
2. **Discovery Agent**: Listens for service announcements and updates
3. **Capability Catalog**: Defines standardized AI service descriptions
4. **Security Manager**: Handles authentication, authorization, and encryption
5. **Protocol Adapters**: Translate between different communication protocols

## 🎨 AI Capability Taxonomy
AIDNet defines a comprehensive taxonomy for AI service classification:

| Category | Service Type | Example Models | Typical Tasks |
|----------|--------------|----------------|---------------|
| **Language** | `_aidnet-llm._tcp` | Llama, GPT, Claude | Text generation, translation, summarization |
| **Vision** | `_aidnet-vision._tcp` | YOLO, CLIP, DALL-E | Object detection, image classification, generation |
| **Audio** | `_aidnet-audio._tcp` | Whisper, VITS, WaveNet | Speech recognition, TTS, audio classification |
| **Multimodal** | `_aidnet-multimodal._tcp` | Flamingo, GPT-4V | Image captioning, video understanding |
| **Embedding** | `_aidnet-embedding._tcp` | BERT, Sentence-BERT | Text embedding, similarity search |

## 🌍 Use Cases

### Smart Home Intelligence
```yaml
Scenario: Home security automation
Camera detects motion → Announces "object-detection" capability
LLM service analyzes description → Provides context understanding
Smart speaker receives alert → Announces "tts" capability
Entire chain executes automatically without cloud dependency
```
### Enterprise AI Mesh
```yaml
Scenario: Cross-department AI resource sharing
Data Science: Analytics models
Engineering: Code generation tools
Design: Image generation services
All discoverable and usable across the organization
```
### Edge Computing Federation
```yaml
Scenario: Distributed AI inference
Multiple edge devices with specialized models
Automatic load balancing based on capability
Cooperative processing of complex tasks
Reduced latency and bandwidth usage
```
## 🏁 Getting Started for Developers
### Project Structure
```
aidnet/
├── core/                    # Core protocol implementation
│   ├── discovery/          # mDNS/DNS-SD discovery
│   ├── protocol/           # AIDNet protocol messages
│   ├── security/           # Authentication & encryption
│   └── registry/           # Service registry
├── sdks/                   # Client SDKs
│   ├── python/             # Python SDK
│   ├── javascript/         # TypeScript/JavaScript SDK
│   └── go/                 # Go SDK
├── adapters/               # Protocol adapters
│   ├── rest/               # REST adapter
│   ├── grpc/               # gRPC adapter
│   └── websocket/          # WebSocket adapter
├── examples/               # Example implementations
├── docs/                   # Documentation
└── tests/                  # Test suites
```

### Development Setup
```bash
# Clone the repository
git clone https://github.com/aidnet-org/aidnet.git

cd aidnet

# Set up Python environment
python -m venv venv

source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -e ".[dev]"

# Run tests
pytest tests/

# Start development server
python -m aidnet.core.server
```
## 🤝 Getting Involved
AIDNet is more than software—it's a community and a standard. We welcome contributions of all types:

### Ways to Contribute
- **Code Development**: Implement features, fix bugs, write tests
- **Documentation**: Improve guides, write tutorials, translate content
- **Protocol Design**: Help design and standardize the AIDNet protocol
- **Community Building**: Share use cases, help other users, write blog posts
- **Testing & Feedback**: Test in your environment, report issues, suggest improvements

### Development Process
1. Check open [Issues](https://github.com/aidnet-org/aidnet/issues) or start a [Discussion](https://github.com/aidnet-org/aidnet/discussions)
2. Fork the repository and create a feature branch
3. Make changes with tests and documentation
4. Submit a Pull Request with a clear description
5. Participate in code review and address feedback

### Communication Channels
- **GitHub Discussions**: For questions, ideas, and community discussions
- **GitHub Issues**: For bug reports and feature requests
- **Documentation**: Comprehensive guides and API references
- **Community Calls**: Monthly video calls (schedule in Discussions)

## 📈 Roadmap

### Phase 1: Core Protocol (Q1 2024)
- [x] Basic mDNS service discovery
- [x] AI capability description schema
- [ ] Python SDK 1.0
- [ ] Security foundation
- [ ] Comprehensive documentation

### Phase 2: Ecosystem Growth (Q2-Q3 2024)
- [ ] JavaScript/TypeScript SDK
- [ ] Go SDK
- [ ] Web administration interface
- [ ] Plugin system for extensibility
- [ ] Performance optimization

### Phase 3: Production Ready (Q4 2024)
- [ ] Enterprise features (RBAC, auditing)
- [ ] High availability clustering
- [ ] Advanced routing and load balancing
- [ ] Formal protocol specification
- [ ] Certification program

### Phase 4: Standardization (2025)
- [ ] IETF/ISO standardization proposal
- [ ] Reference implementations in multiple languages
- [ ] Vendor certification program
- [ ] Global community adoption

## 📄 License

Copyright 2024 The AIDNet Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## 🙏 Acknowledgments
AIDNet stands on the shoulders of giants:
- **mDNS/DNS-SD** pioneers for zero-configuration networking
- **Apache Software Foundation** for the licensing and governance model
- **CNCF projects** for inspiration in cloud-native architectures
- **OpenAI, Anthropic, and open-source AI communities** for advancing AI capabilities
- **Early contributors and adopters** who believe in decentralized AI

## 🔗 Links
- **Website**: https://aidnet.org (coming soon)
- **Documentation**: https://docs.aidnet.org
- **GitHub**: https://github.com/aidnet-org/aidnet
- **Discussions**: https://github.com/aidnet-org/aidnet/discussions
- **Issues**: https://github.com/aidnet-org/aidnet/issues

---
<p align="center">
  <i>"The network is the computer. The computer is intelligent. Let's connect them."</i>
  <br>
  <b>Join us in building the future of decentralized AI.</b>
</p>
