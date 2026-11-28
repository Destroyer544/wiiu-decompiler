# Wii U Decompiler & Reconstruction Suite

**A high-performance Wii U reverse-engineering and C++ reconstruction toolkit for Windows.**

The goal of this project is to build a complete reverse-engineering suite capable of analyzing Wii U game files, reconstructing readable C++ code, and generating native C++ projects from compiled Wii U binaries.

Designed for large games such as *The Legend of Zelda: Breath of the Wild*, the tool aims to combine automated binary analysis, PowerPC Espresso instruction decoding, control-flow reconstruction, type recovery, and native code generation in one application.

> **Project status:** In development. Features are implemented progressively. Planned capabilities should not be considered available until they are implemented and tested.

---

## Features

### Binary analysis
- Recursive scanning of complete Wii U game directories.
- Automatic detection of RPX, RPL, ELF, SARC, BYML, BFRES, and other file formats.
- RPX/RPL executable parsing.
- Section, symbol, import, export, and relocation analysis.
- Module dependency and reference tracking.
- Address mapping and cross-module analysis.

### PowerPC Espresso analysis
- PowerPC Espresso instruction decoding.
- Disassembly with address and instruction information.
- Function discovery and boundary detection.
- Control-flow graph generation.
- Call graph construction.
- Register and stack analysis.
- Branch, memory access, and cross-reference analysis.
- Unsupported instruction reporting.

### Decompilation
- Intermediate Representation (IR).
- Static Single Assignment (SSA) analysis.
- Control-flow reconstruction.
- Data-flow analysis.
- Function argument and return-value recovery.
- Type and structure inference.
- Global variable identification.
- Readable C++ code generation.

### Three reconstruction targets

The project aims to support three distinct output modes.

| Target | Description |
|---|---|
| Source reconstruction | Reconstruct readable, high-level C++ representations of the original program. |
| Native PC port | Generate a C++ project designed to replace Wii U platform services with PC implementations. |
| Static recompilation | Translate PowerPC guest instructions into native C++ while preserving guest execution semantics. |

**Important:** Decompiled output is reconstructed code, not necessarily the original source code. Original comments, variable names, formatting, and other information removed during compilation cannot generally be recovered perfectly.

### Performance
- Multithreaded binary analysis.
- Parallel function processing.
- Incremental analysis.
- Persistent caching.
- Memory-mapped file access where appropriate.
- Optimized memory allocation.
- Large-project support.
- Performance benchmarks.

### User interfaces
- Windows graphical interface.
- Command-line interface.
- MCP server integration for AI development tools.
- Project and analysis database.
- Export and validation tools.

---

## Technology Stack

| Component | Technology |
|---|---|
| Main language | C++23 |
| Platform | Windows 10 / Windows 11 x64 |
| Build system | CMake |
| GUI | Qt 6 |
| Parallel processing | oneTBB |
| Database | SQLite |
| Logging | spdlog |
| Testing | GoogleTest |
| Benchmarking | Google Benchmark |
| Optional compiler infrastructure | LLVM |
| AI integration | Model Context Protocol (MCP) |

---

## Project Architecture

The application is designed around independent analysis and reconstruction components.

```text
WiiUDecompiler/
│
├── src/
│   ├── core/              # Core application infrastructure
│   ├── scanner/           # Game directory scanning
│   ├── formats/           # RPX, RPL, ELF and resource parsers
│   ├── ppc/               # PowerPC Espresso decoder
│   ├── analysis/          # Function and control-flow analysis
│   ├── ir/                # Intermediate Representation and SSA
│   ├── types/             # Type and structure recovery
│   ├── decompiler/        # C++ reconstruction
│   ├── recompilation/     # Static recompilation backend
│   ├── native_pc/         # Native PC compatibility layer
│   ├── project/           # Project management and generation
│   ├── database/          # Persistent analysis database
│   ├── mcp/               # MCP server
│   ├── cli/               # Command-line interface
│   └── gui/               # Qt graphical interface
│
├── include/
├── tests/
├── benchmarks/
├── docs/
├── third_party/
├── CMakeLists.txt
└── README.md
```

*The directory structure represents the intended architecture and may evolve during development.*

---

## Requirements

- Windows 10 or Windows 11 (64-bit).
- C++23-compatible compiler.
- CMake.
- Qt 6 development libraries.
- Git.
- Required dependencies listed in the project build configuration.

A Visual Studio installation with the C++ desktop development workload is recommended.

---

## Building

Clone the repository:

```bash
git clone https://github.com/Destroyer544/wiiu-decompiler.git
cd WiiUDecompiler
```

Configure the project:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

Build:

```bash
cmake --build build --config Release --parallel
```

Run the application:

```bash
build/Release/wiiu-decompiler.exe --help
```

> Build instructions will be updated as the project and its dependencies are finalized.

---

## Command-Line Interface

The planned CLI supports automated analysis and export workflows.

```bash
# Scan a complete Wii U game directory
wiiu-decompiler scan "D:\Games\BOTW"

# Analyze the game
wiiu-decompiler analyze "D:\Games\BOTW"

# Display project status
wiiu-decompiler status BOTW

# List executable modules
wiiu-decompiler modules BOTW

# List discovered functions
wiiu-decompiler functions BOTW

# Inspect a function
wiiu-decompiler function BOTW 0x12345678

# Export reconstructed C++
wiiu-decompiler export BOTW --target source --language cpp

# Generate a native PC project
wiiu-decompiler export BOTW --target native-pc --language cpp

# Generate a static recompilation project
wiiu-decompiler export BOTW --target recompilation --language cpp

# Build generated output
wiiu-decompiler build BOTW

# Validate generated output
wiiu-decompiler validate BOTW
```

These commands describe the intended interface; availability depends on implementation progress.

---

## MCP Integration

The planned MCP server will allow compatible AI assistants and development tools to inspect and interact with analyzed Wii U projects.

Planned capabilities include:

- Retrieve project status.
- List executable modules.
- Inspect functions and disassembly.
- Retrieve reconstructed pseudocode.
- Search symbols and strings.
- Find cross-references.
- Inspect callers and callees.
- Compare functions.
- Annotate and rename functions.
- Export reconstructed projects.
- Validate generated output.

The goal is to make reverse-engineering information accessible to tools such as Claude, Codex, and other MCP-compatible clients.

---

## Accuracy & Limitations

This project aims for accurate semantic reconstruction, not fictional recovery of unavailable source code.

Some information is permanently lost during compilation, including:
- Original comments.
- Original formatting.
- Some variable and function names.
- Certain high-level types and abstractions.
- Compiler-specific source constructs.

The quality of reconstructed output depends on available symbols, relocations, binary metadata, instruction patterns, and analysis confidence.

Static recompilation and native PC porting also require correct handling of Wii U system behavior, including memory, graphics, audio, input, and platform APIs.

Unsupported instructions or platform features must be reported explicitly rather than silently replaced with incorrect implementations.

---

## Development Roadmap

- [ ] Core infrastructure and project management
- [ ] Recursive Wii U game scanner
- [ ] RPX/RPL/ELF parsing
- [ ] PowerPC Espresso instruction decoder
- [ ] Function discovery
- [ ] Control-flow and call graph analysis
- [ ] Intermediate Representation and SSA
- [ ] Type and structure recovery
- [ ] C++ decompilation backend
- [ ] Static recompilation backend
- [ ] Native PC compatibility layer
- [ ] Generated CMake projects
- [ ] Persistent analysis database
- [ ] Multithreaded analysis and caching
- [ ] Qt graphical interface
- [ ] Command-line interface
- [ ] MCP integration
- [ ] Differential validation and testing
- [ ] Release packaging

---

## Design Principles

1. **Real analysis, not simulated output.** Every reported result must come from actual binary analysis.
2. **Semantic accuracy.** Preserve guest instruction behavior and execution semantics.
3. **Performance.** Support large game directories through parallel processing and incremental analysis.
4. **Transparency.** Clearly identify uncertain results and unsupported instructions.
5. **Reproducibility.** Keep analysis results persistent and generated projects reproducible.
6. **Modularity.** Keep parsing, analysis, decompilation, recompilation, and UI components independent.
7. **Buildable output.** Generated projects should include the source, dependencies, and build configuration needed to compile.

---

## Contributing

Contributions, bug reports, technical discussions, and reverse-engineering research are welcome.

When submitting changes:
- Include tests for new functionality.
- Avoid unverified assumptions about Wii U binary formats.
- Document unsupported instructions and edge cases.
- Keep performance in mind when modifying analysis pipelines.
- Verify that changes compile and pass relevant tests.

---

## Disclaimer

This project is intended for educational purposes, software preservation, interoperability research, and authorized reverse engineering.

It is not affiliated with, endorsed by, or associated with Nintendo.

*The Legend of Zelda* and Wii U are trademarks of their respective owners.

Users are responsible for ensuring that their use of this software complies with applicable laws and respects intellectual property rights.

---

## License

License: **Apache 2.0**
