# ⚠️ IMPORTANT: zAPI Has Been Upgraded to LingoFuse

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/](https://zpascal.net/) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/zAPI/issues)

> Chinese version: [readme.md](readme.md) | English version: [readme_en.md](readme_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

**The zAPI codebase remains available, but active development has moved to LingoFuse. All new features, Agent communication enhancements, and long-term support are now hosted at:**

---

## 🚀 [LingoFuse — Neural Communication Foundation for the Agent Era](https://github.com/PassByYou888/LingoFuse)

LingoFuse builds on zAPI's cross-language RPC core with:
- **Dynamic Agent Communication** (`LF_Generate_AppName` + `LF_BindApp`)
- **Ordered Streaming Notifications** (`LF_Sequenced_Notify`)
- **Deployment Mode** (unordered startup) + **Overlap Connections** (multi-app colocation)
- Enhanced **AI code generation toolchain** (Pascal → structured IR → polyglot clients)
- Cross-platform **HTTP Bridge (bridge.py)** — raw binary passthrough, higher performance

👉 **Visit the LingoFuse repository now:**
**[https://github.com/PassByYou888/LingoFuse](https://github.com/PassByYou888/LingoFuse)**

---

# zAPI — Make All Programming Languages Talk on Equal Terms

**zAPI** is a **cross-language RPC framework** based on **pure C ABI**, enabling services written in 10+ languages — C++, Python, Go, Rust, Java, C#, Pascal, PHP, Node.js, and more — to call each other as easily as calling local functions.

> **Core Promise:** No IDL, no code generation, no new protocols to learn — use your familiar language, call the world.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20BSD-blue)](https://github.com/PassByYou888/zAPI)
[![Rust](https://img.shields.io/badge/Rust-🦀-orange)](https://www.rust-lang.org/)
[![Go](https://img.shields.io/badge/Go-🐹-00ADD8)](https://golang.org/)
[![Python](https://img.shields.io/badge/Python-🐍-3776AB)](https://www.python.org/)
[![Java](https://img.shields.io/badge/Java-☕-007396)](https://www.java.com/)
[![C#](https://img.shields.io/badge/C%23-🔷-512BD4)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![C++](https://img.shields.io/badge/C%2B%2B-⚡-00599C)](https://isocpp.org/)
[![Pascal](https://img.shields.io/badge/Pascal-📐-E34F26)](https://www.freepascal.org/)
[![PHP](https://img.shields.io/badge/PHP-🐘-777BB4)](https://www.php.net/)
[![Node.js](https://img.shields.io/badge/Node.js-🟢-339933)](https://nodejs.org/)

---

## 🌟 About This Project: Open Source & Non-Commercial

**zAPI is a fully open, non-commercial open-source project.**

- ✅ **Always Free**: MIT licensed — any individual, team, or organization can use it freely, including for commercial purposes
- ✅ **No Commercial Ties**: No paid features, no subscription plans, no "enterprise edition"
- ✅ **Community Driven**: All development decisions come from community contributors, not a commercial entity
- ✅ **Open Collaboration**: Contributions of all kinds are welcome — code, docs, tests, issue discussions
- ✅ **Transparent Development**: All source code is public, builds are reproducible, no closed-source components

> 💡 **Our Belief:** Cross-language communication should be a fundamental right for every developer, not limited by commercial barriers. zAPI will always remain open, free, and community-driven.

---

## 📦 One C ABI, Infinite Possibilities

zAPI is built on a **pure C dynamic library**. Any language that supports FFI can connect. No IDL, no code generation, no complex configuration — **just a header file, and your functions can run across languages, processes, and machines**.

```c
// Register an API in C
static void __cdecl AddCallback(void* trigger, void* input, void* output) {
    int a, b;
    API_ReadBuffer((TDataHnd)input, &a, sizeof(a));
    API_ReadBuffer((TDataHnd)input, &b, sizeof(b));
    int sum = a + b;
    API_WriteBuffer((TDataHnd)output, &sum, sizeof(sum));
}

int main() {
    // The library is loaded automatically when the first API function is called.
    // No manual API_LoadLibrary() is needed.
    TAppHnd app = API_Create_APPHnd("Calc", "Calculator");
    API_Reg_Call(app, "add", "Add two ints", NULL, AddCallback);
    // Prepare network...
    API_Prepare_Service("0.0.0.0", "127.0.0.1:9898");
    API_Prepare_Client("127.0.0.1:9898", app);
    API_Prepare_Done();
    // This API can now be called from any language
}
```

---

## 🚀 Key Features

- **🌍 10+ Language Bindings** — C++, Python, Go, Rust, Java, C#, Pascal, VB.NET, PHP, Node.js, Web.js — out of the box
- **⚡ High Performance** — IPC mode < 1ms latency, 10,000+ requests/second
- **🔌 Dual Communication Modes** — TCP (cross-machine) + IPC (same-machine microsecond latency)
- **🔄 Automatic Service Discovery** — C4-based service mesh with auto-registration, discovery, and load balancing
- **🛡️ Fault Tolerance & Reconnection** — Auto-reconnect on disconnect; services re-register automatically
- **🧵 Full Thread Safety** — All APIs support concurrent calls
- **📦 Zero-Copy Transfer** — Direct internal buffer access for maximum performance
- **🎯 Two Call Modes** — Request-Response (Call) + One-Way Notification (Notify)
- **🔧 Dynamic API Unregistration** — `API_UnReg` – remove an API at runtime; broadcast change to all peers (~3s propagation)
- **⚙️ Runtime Configuration** — `API_SetOption` – adjust authentication, wait‑connection, IPC thread pool, etc. without restart
- **🔧 Zero-Configuration Startup** — Auto-generates config file on first run; tune without recompilation

---

## 🎯 Supported Languages

zAPI supports two integration models:

- **Native FFI Bindings** – Languages that can directly load C libraries via FFI (C, C++, Python, Go, Rust, Java, C#, Pascal, VB.NET).
- **HTTP Gateway (ZAPI Bridge)** – Languages that cannot directly load C libraries, using a lightweight HTTP → zAPI gateway (PHP, Node.js, Web.js, and any language with HTTP support).

- **C++** — Native FFI (RAII); docs: [📖 Guide](./C++/API%20Hub%20Tool%20C++%20使用指南.md) (CN); examples: [7 examples](./C++)
- **C** — Native FFI (explicit load); docs: [📖 Guide](./C++/API%20Hub%20Tool%20C%20语言使用指南.md) (CN); examples: [7 examples](./C++)
- **Python** — Native FFI (`ctypes` + `@expose`); docs: [📖 Complete Guide](./Py/从零到一，掌握多语言互调.md) (CN); examples: [20+ examples](./Py/examples/)
- **Go** — Native FFI (CGO); docs: [📖 Complete Guide](./Go/API%20Hub%20for%20Go%20从零到一掌握多语言互调.md) (CN); examples: [14 examples](./Go/demos/)
- **Rust** — Native FFI (`libloading` + RAII); docs: [📖 Guide](./rust/zAPI%20Rust%20使用指南.md) (CN); examples: [14 examples](./rust/examples/)
- **Java** — Native FFI (JNA + AutoCloseable); docs: [📖 Guide](./java/API%20Hub%20Java%20使用指南.md) (CN); examples: [4 examples](./java/demo/)
- **C#** — Native FFI (P/Invoke + .NET 8+); docs: [📖 Complete Guide](./C%23/API%20Hub%20Tool%20for%20C%23%20—%20完整使用指南.md) (CN); examples: [7 examples](./C%23/)
- **VB.NET** — Native FFI (P/Invoke); docs: [📖 Guide](./VB.NET/老哥别卷了,%20你的%20VB.NET%20代码今天开始全栈通杀.md) (CN); examples: [5 examples](./VB.NET/)
- **Pascal (Delphi/FPC)** — Native FFI (`external` auto-load); docs: [📖 Complete Guide](./pascal/API%20Hub%20Tool%20for%20Pascal.md) (CN); examples: [3 examples](./pascal/)
- **PHP** — HTTP Gateway (ZAPI Bridge); docs: [📖 Bridge Guide](./Py/bridge/📖%20ZAPI%20Bridge%20完整使用手册.md) (CN); examples: [PHP client](./Py/bridge/PHP/)
- **Node.js v2.0** — HTTP Gateway (ZAPI Bridge); docs: [📖 Bridge Guide](./Py/bridge/📖%20ZAPI%20Bridge%20完整使用手册.md) (CN); examples: [Node.js client](./Py/bridge/node.js/)
- **Web.js (Browser)** — HTTP Gateway (ZAPI Bridge); docs: [📖 js_api Guide](./Py/web/js_api.py%20使用指南.md) (CN); examples: [js_api example](./Py/web/js_api.py)

> **Node.js v2.0** now uses the **ZAPI Bridge** — a lightweight Python HTTP gateway that provides full bidirectional cross-language calling without native dependencies. This replaces the previous npm-based approach. For details, see the [Bridge Complete Guide](./Py/bridge/📖%20ZAPI%20Bridge%20完整使用手册.md).

> Any language that supports the C ABI can be integrated — you can even write bindings for your own language.

---

## 🚀 5-Minute Quick Start

### Step 1: Get the Dynamic Library

Download the appropriate libraries for your platform from [Releases](https://github.com/PassByYou888/zAPI/releases):

- **Windows 64-bit** — core library `z_api_hub64.dll`, IPC dependency `z_ipc_64.dll`
- **Linux** — core library `libz_api_hub.so`, IPC dependency `libz_ipc.so`
- **macOS** — core library `libz_api_hub.dylib`, IPC dependency `libz_ipc.dylib`

Place them in your executable directory or system library path.

### Step 2: Write a Service in Python

```python
# service.py
from api_hub import Server

app = Server("Calculator")

@app.expose("add")
def add(a: int, b: int) -> int:
    return a + b

if __name__ == "__main__":
    app.start("ipc:calc_service")
    input("Press Enter to stop...")
    app.stop()
```

### Step 3: Write a Client in Go (Native FFI)

```go
package main

import (
    "fmt"
    "github.com/PassByYou888/zAPI/api_hub"
)

func main() {
    client, _ := api_hub.NewClient()
    client.PrepareClient("ipc:calc_service")
    client.PrepareDone()

    param, _ := client.CreateDataHnd("add")
    client.WriteInt32(param, 10)
    client.WriteInt32(param, 20)

    result, _ := client.Call("Calculator", param, 3000)
    sum, _ := client.ReadInt32(result)

    fmt.Printf("10 + 20 = %d\n", sum)  // Output: 10 + 20 = 30
}
```

### Step 4: Or Write a Client in PHP (HTTP Gateway)

```php
<?php
require_once 'Py/bridge/PHP/ZAPIBridgeClient.php';

$client = new ZAPIBridgeClient('http://127.0.0.1:8080/v1');
$result = $client->invoke('Calculator', 'add', [10, 20]);
echo "10 + 20 = " . $result . "\n";  // Output: 10 + 20 = 30
?>
```

**Run:**
```bash
# Terminal 1: Start Python service
python service.py

# Terminal 2: Start ZAPI Bridge (HTTP gateway)
cd Py/bridge
python zapi_bridge.py

# Terminal 3: Run Go client (native)
go run client.go

# Or run PHP client (via HTTP gateway)
php client.php
```

**Python service called by Go (native) or PHP (via HTTP gateway) — no extra configuration needed.**

---

## 🛠️ Building zAPI from Source

If you need to build the zAPI dynamic library from source (e.g., for special platforms or custom builds), please refer to the complete build guide:

> 📖 **[《CONTRIBUTING.md》—— zAPI Build Guide](./src/CONTRIBUTING.md)**

The guide covers:

- Platform — Build Method
- **Windows** — Install Lazarus → `lazbuild z_api_hub.lpi`
- **Linux (with Lazarus package)** — Install Lazarus via package manager → `lazbuild z_api_hub.lpi`
- **Linux (no Lazarus / FPC version too low)** — Build `lazbuild` manually (using FPC 3.3.1) → build zAPI

**Core build command (prerequisite: Lazarus installed, FPC ≥ 3.2.2):**

```bash
git clone --recursive https://github.com/PassByYou888/zAPI.git
cd zAPI/src
lazbuild z_api_hub.lpi
```

> ⚠️ **Note**: You must use the `--recursive` flag when cloning to pull all submodules (zIPC, mimalloc4p). FPC version must be ≥ 3.2.2; otherwise, please refer to the "Manual lazbuild Build" route in the build guide.

---

## 📊 Performance Benchmarks

**Test Environment:** CPU environment / Ubuntu 22.04

- Same-machine IPC (named pipe) — avg latency (p50) **< 0.8 ms**, max throughput ~12,000 req/s; use case: Single-node microservices, edge computing
- Local TCP loopback — avg latency (p50) ~2.5 ms, max throughput ~6,500 req/s; use case: Development/testing environments
- Cross-machine LAN TCP — avg latency (p50) ~5-15 ms, max throughput Bandwidth-limited; use case: Production distributed deployment

**Comparison Reference:**

- zAPI (IPC) — typical latency < 1 ms, overhead Baseline
- zAPI (TCP) — typical latency ~2-3 ms, overhead +2-3 ms
- gRPC (TCP) — typical latency ~5-8 ms, overhead +4-6 ms
- HTTP REST (JSON) — typical latency ~10-20 ms, overhead +9-18 ms

**Why so fast?**
1. **Zero-copy data transfer:** `API_GetBuffer()` returns internal pointers directly
2. **Binary protocol:** No JSON/Protobuf encoding/decoding overhead
3. **C-level concurrency scheduling:** Callbacks execute in C thread pools, unaffected by Python/Node GILs

---

## 🐝 Cross Demo: Multi-Language Distributed Computing Demonstration

Want to see load balancing in action across 10+ languages with your own eyes? **Cross Demo** is a demonstration cluster built with fewer than 200 lines of code. It lets you launch any number of worker nodes in Python, Go, Rust, Java, C#, Pascal, and more — all automatically registering with the same service mesh, with client requests evenly distributed by the C4 mesh.

- [🚀 Cross Demo: Full Language Playbook](./🚀%20Cross%20Demo%20全语言实战手册.md) — One-click operation guide for launching nodes in every language, with detailed command-line steps.
- [🚀 Cross Demo: A Visual "Swarm" of Distributed Computing 🐝](./🚀%20Cross%20Demo：分布式计算的可视化“蜂群”%20🐝.md) — Deep dive into load-balancing principles, binary serialization protocols, and the underlying mechanisms of cross-language interoperability.

> No matter which language you use, Cross Demo lets you experience zAPI's "language transparency" and "automatic governance" firsthand. We recommend trying Cross Demo right after completing the "5-Minute Quick Start" to feel the power of a multi-language cluster.

---

## 🌐 Full Language Interoperability Matrix

**Any language client can call any language server:**

**All combinations work (✅)**: servers support C++, Python, Go, Rust, Java, C#, Pascal; clients support C++, Python, Go, Rust, Java, C#, Pascal, PHP, Node, Web; all 70 combinations (7 server types × 10 client types) are supported.

> PHP and Node.js clients use the ZAPI Bridge (HTTP gateway) to communicate with all servers.

---

## 📂 Project Structure

- `Binary/` — dynamic libraries and executables
- `Binary/z_api_hub64.dll` — core dynamic library
- `Binary/z_ipc_64.dll` — IPC support library
- `src/` — ⭐ core source code and build scripts
- `src/z_api_hub.lpi` — main project file (builds the dynamic library)
- `src/CONTRIBUTING.md` — complete build guide
- `C++/` — C/C++ bindings + examples
- `Py/` — Python bindings + 20+ examples
- `Py/api_hub/` — Python core bindings
- `Py/bridge/` — 🌉 ZAPI Bridge (PHP/Node.js/Pascal HTTP gateway)
- `Py/bridge/PHP/` — PHP client library
- `Py/bridge/node.js/` — Node.js client library (v2.0)
- `Py/bridge/pascal/` — Pascal Bridge examples
- `Py/cross/` — ⭐ cross-language Cross Demo (multi-language load-balancing demo)
- `Py/cross/nodejs/` — Node.js client examples
- `Py/cross/php/` — PHP client examples
- `Py/node/` — Node.js gateway (legacy, replaced by Bridge)
- `Py/web/` — Web.js browser gateway
- `Go/` — Go bindings + 14 examples
- `java/` — Java bindings + JNA
- `rust/` — Rust bindings + 14 examples
- `C#/` — C# bindings + 7 examples
- `VB.NET/` — VB.NET bindings + 5 examples
- `pascal/` — Pascal complete documentation
- `node/` — Node.js client examples (legacy)

---

## 🧩 ZAPI HTTP Bridge

The **ZAPI Bridge** is an HTTP ↔ zAPI gateway that enables bidirectional cross‑language calls for PHP, Node.js, and any language that can make HTTP requests.

**Key Features:**
- 🌉 **Bidirectional**: Call zAPI services from PHP/Node.js, and expose PHP/Node.js functions as zAPI services
- 🐘 **PHP Support**: Full client library with `invoke()`, `notify()`, `registerHook()`, `unregisterHook()`
- 🟢 **Node.js v2.0**: Modern client with Promise-based API, replaces legacy npm-based approach
- 📦 **Zero Native Dependencies**: No FFI, no compilation — just HTTP
- 🚀 **High Performance**: Typical latency 1-3ms for local calls
- 🔧 **Hot Registration**: Register/unregister webhooks at runtime

### Bridge Documentation
- [📖 ZAPI Bridge Complete Guide](./Py/bridge/📖%20ZAPI%20Bridge%20完整使用手册.md)
- [🐍 Python Dependencies](./Py/bridge/ZAPI%20Bridge%20Python%20依赖清单.md)
- [🛠️ Development Pitfalls](./Py/bridge/ZAPI%20桥接开发踩坑记录.md)
- [🧪 Cross‑Language Test Suite](./Py/bridge/run_cross_test.ps1)

### PHP Client Example
```php
require_once 'ZAPIBridgeClient.php';
$client = new ZAPIBridgeClient('http://127.0.0.1:8080/v1');
$result = $client->invoke('Calculator', 'add', [10, 20]);
```

### Node.js Client Example (v2.0)
```javascript
const { ZAPIBridgeClient } = require('./ZAPIBridgeClient');
const client = new ZAPIBridgeClient('http://127.0.0.1:8080/v1');
const result = await client.invoke('Calculator', 'add', [10, 20]);
```

---

## 🔒 Thread Safety & Callback Execution Context

> **All zAPI functions are fully thread-safe.** You can call `API_Call` from thousands of threads concurrently — the library handles it all.

**But pay attention to callback execution context:**

Callbacks (`TAPI_Call` / `TAPI_Notify`) execute in **background thread pools**. This means:

- ❌ **NEVER** call `API_Call` or `API_Notify` from within a callback — may deadlock
- ❌ **NEVER** perform long-running blocking operations in callbacks
- ❌ **NEVER** directly access UI components from callbacks
- ✅ **Recommended:** Offload expensive tasks to your own worker threads asynchronously

```cpp
// ❌ WRONG: Calling API_Call inside a callback
static void __cdecl BadCallback(void* trigger, void* input, void* output) {
    // DEADLOCK RISK!
    TDataHnd result = API_Call("OtherApp", input, 5000);
}

// ✅ CORRECT: Offload task asynchronously
static void __cdecl GoodCallback(void* trigger, void* input, void* output) {
    // Push request to a queue; worker thread handles it
    WorkQueue.push(input);
    // Return immediately
}
```

---

## 🏗️ Architecture

```mermaid
flowchart TB
  APP["Application layer: C++ / Python / Go / Rust / Java / C# / Pascal / VB.NET / C / PHP / Node.js / Web.js"]
  ABI["Unified C ABI dynamic library layer (z_api_hub)"]
  MESH["C4 distributed service mesh: auto-discovery · load balancing"]
  TCP["TCP (cross-machine)"]
  IPC["IPC (same-machine)"]
  BRIDGE["ZAPI Bridge (HTTP gateway)"]
  HTTP["PHP / Node.js / Web.js / any HTTP client"]
  APP --> ABI --> MESH
  MESH --> TCP
  MESH --> IPC
  HTTP --> BRIDGE --> MESH
```

---

## 📖 Documentation

### Quick Start (English Overview)
- [zAPI: Make All Languages Talk](./pascal/zAPI：让所有编程语言平等对话的分布式服务网格.md) (CN) — Project overview
- [zAPI Empire Treasure Map](./pascal/zAPI%20帝国藏宝图：一分钟速通全语言版图.md) (CN) — Project structure overview

### Complete Guides
> Also check the [Pascal Demo](./pascal/Pascal%20Demo%20使用说明Delphi+%20Free%20Pascal.md) for a quick start.
 (Chinese — Use AI/Translation Tools)

- **C++** — [API Hub Tool C++ Guide](./C++/API%20Hub%20Tool%20C++%20使用指南.md)
- **C** — [API Hub Tool C Guide](./C++/API%20Hub%20Tool%20C%20语言使用指南.md)
- **Python** — [Master Multi-Language Interop from Zero](./Py/从零到一，掌握多语言互调.md)
- **Go** — [API Hub for Go — Complete Guide](./Go/API%20Hub%20for%20Go%20从零到一掌握多语言互调.md)
- **Rust** — [zAPI Rust Guide](./rust/zAPI%20Rust%20使用指南.md)
- **Java** — [API Hub Java Guide](./java/API%20Hub%20Java%20使用指南.md)
- **C#** — [API Hub Tool for C# — Complete Guide](./C%23/API%20Hub%20Tool%20for%20C%23%20—%20完整使用指南.md)
- **VB.NET** — [VB.NET Full-Stack Domination](./VB.NET/老哥别卷了,%20你的%20VB.NET%20代码今天开始全栈通杀.md)
- **Pascal** — [API Hub Tool for Pascal — Complete Guide](./pascal/API%20Hub%20Tool%20for%20Pascal.md)
- **PHP** — [ZAPI Bridge Complete Guide](./Py/bridge/📖%20ZAPI%20Bridge%20完整使用手册.md)
- **Node.js** — [ZAPI Bridge Complete Guide](./Py/bridge/📖%20ZAPI%20Bridge%20完整使用手册.md)
- **Web.js** — [js_api.py Guide](./Py/web/js_api.py%20使用指南.md)

### Architecture Case Studies (Chinese)
- [Go Microservices: Replacing gRPC with zAPI — 60% Lower Latency](./Go/Go%20微服务架构实战：用%20zAPI%20替换%20gRPC%20后，我们的延迟大幅降低.md)
- [Python Microservices: Why We Chose zAPI Over Flask](./Py/web/Python%20微服务选型：为什么我们用%20zAPI%20替代%20Flask%20作为推理服务网关.md)
- [Browser Calling C++: Three Solutions Compared](./Py/web/浏览器调用%20C++%20的三种方案对比：为什么我们选择了%20zAPI%20网关.md)

---

## 🤝 Contributing

We welcome all forms of contribution:

- 🐛 Report bugs
- 💡 Suggest new features
- 📝 Improve documentation
- 🔧 Submit Pull Requests
- 🌍 Write bindings for more languages

> **Build Guide**: If you need to build the zAPI dynamic library from source, please refer to [CONTRIBUTING.md](./src/CONTRIBUTING.md).

---

## 📄 License

**MIT License** — Free to use, modify, and distribute, even for commercial projects.

---

## ⭐ Star Support

If this project helps you, please give us a Star! Your support keeps us motivated.

---

**Make all languages talk to each other.**

[GitHub](https://github.com/PassByYou888/zAPI) · [Issues](https://github.com/PassByYou888/zAPI/issues) · [Releases](https://github.com/PassByYou888/zAPI/releases)

---

## Dependencies

- Toolchains, third-party components, models and other dependencies required for building and running are described in the corresponding sections above.
- Related repositories and projects: [LingoFuse](https://github.com/PassByYou888/LingoFuse).

---

## Technology Systems

Classified by source files:

- Cross-Language RPC & Distributed Systems (S07)
- Server stack: Network & I/O Engine (S03), Classic ZNet Networking (S04), C4 Server (S05), Server VM (S06)
- Core Library (S01)
- Object Data & Storage (S02)

---

## Code Statistics

- Code lines (non-empty, non-comment): 286,961
- Physical lines: 364,266
- Code files: 377
- Language breakdown: Pascal 266,905 (93.0%); C# 4,385 (1.5%); Python 3,638 (1.3%); C/C++ 3,008 (1.0%); Go 2,012 (0.7%); Other languages 7,013 (2.4%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 3,728,421 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 74,568,420 input tokens, about 29,827,368 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥1,476 ($208)
- Claude (Claude Sonnet 5.5/5.6): about ¥3,177 ($447)
- GPT (GPT-6.2 Sol): about ¥3,177 ($447)

---

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), maintaining the Z-family open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
