# Ahmed Mohamed Mostafa

Computer Engineering and Software Systems graduate, Faculty of Engineering, Ain Shams University (dual degree with the University of East London). Based in Cairo, Egypt.

I work across the stack, from HDL and bare-metal firmware to distributed systems and LLM-assisted developer tooling. For my graduation project I built the change propagation engine of an AI-assisted SDLC toolkit for AUTOSAR embedded C.

**Languages:** C, C++, Python, Java, JavaScript (Node.js), Dart, SQL, VHDL, Verilog / SystemVerilog, MATLAB

**Areas:** embedded and real-time systems, distributed and parallel computing, software design and testing, machine learning and LLM tooling, computer architecture

## Graduation project

**AI-Powered SDLC for AUTOSAR Embedded C** (September 2025 to June 2026, sponsored by eJad)

A team toolkit covering requirement review, static analysis and fixing, unit test generation and change propagation. My part, the change propagation engine: when a requirement changes, the engine locates the affected C functions, generates the change with an LLM, validates it through a five-stage gate (syntax, build, static analysis, symbol and semantic checks) and keeps requirement-to-code traceability up to date. Delivered as a CLI and a VS Code extension (Python, Tree-sitter, Gemini, cppcheck, TypeScript). Source code is private under the sponsor agreement.

## Selected projects

| Project | Summary | Stack |
|---|---|---|
| [distributed-web-crawler-aws](https://github.com/ahmed-muhamad/distributed-web-crawler-aws) | Fault-tolerant distributed crawler and search engine across EC2 instances coordinated through SQS | Python, AWS EC2, SQS, S3 |
| [parallel-nbody-simulation](https://github.com/ahmed-muhamad/parallel-nbody-simulation) | Sequential, OpenMP and MPI solvers sharing one physics core, with speed-up measurements | C++, OpenMP, MPI |
| [vaultguard-password-manager](https://github.com/ahmed-muhamad/vaultguard-password-manager) | Password vault with client-side AES-256-GCM, Argon2id and TOTP checked over TLS | Python |
| [mips-processor-vhdl](https://github.com/ahmed-muhamad/mips-processor-vhdl) | Single-cycle 32-bit MIPS processor, verified by running a test program in simulation | VHDL |
| [smartdrive-freertos-safety-system](https://github.com/ahmed-muhamad/smartdrive-freertos-safety-system) | Automotive safety controller with concurrent FreeRTOS tasks on Tiva C | C, FreeRTOS |
| [algorithms-design-analysis](https://github.com/ahmed-muhamad/algorithms-design-analysis) | Eight puzzles solved with divide and conquer, greedy, dynamic programming and search | C++ |

## University projects

**Systems, distributed and embedded**

- [minix3-kernel-modifications](https://github.com/ahmed-muhamad/minix3-kernel-modifications): new schedulers, multi-level paging with FIFO and LRU replacement, and extent-based ext2 allocation in MINIX 3
- [yocto-qt5-chat](https://github.com/ahmed-muhamad/yocto-qt5-chat): custom Yocto layer building embedded Linux images for a Qt5 TCP chat server and client
- [tivac-smart-home-controller](https://github.com/ahmed-muhamad/tivac-smart-home-controller): bare-metal Tiva C firmware with a Python control application
- [smartnest-villa-iot](https://github.com/ahmed-muhamad/smartnest-villa-iot): IoT smart home platform for a three-floor villa in Cisco Packet Tracer
- [http2-server-python](https://github.com/ahmed-muhamad/http2-server-python): socket-level web server built in phases toward HTTP/2

**Hardware design and verification**

- [atm-bank-system-verilog](https://github.com/ahmed-muhamad/atm-bank-system-verilog): ATM controller FSM with a SystemVerilog testbench, assertions and functional coverage
- [vericher-testbench-generator](https://github.com/ahmed-muhamad/vericher-testbench-generator): Python tool that parses Verilog and generates exhaustive testbenches
- [logic-design-alu-sequential-circuit](https://github.com/ahmed-muhamad/logic-design-alu-sequential-circuit): 4-bit ALU and sequence counter built from TTL logic

**Software engineering**

- [hrms-tdd-java](https://github.com/ahmed-muhamad/hrms-tdd-java): HR management system developed test-first with JUnit
- [job-portal-design-patterns](https://github.com/ahmed-muhamad/job-portal-design-patterns): recruitment platform applying Gang of Four design patterns
- [c-compiler-frontend-java](https://github.com/ahmed-muhamad/c-compiler-frontend-java): lexer, recursive-descent parser and symbol table for a subset of C
- [nursery-management-system-django](https://github.com/ahmed-muhamad/nursery-management-system-django): nursery website and student portal with SDD and test plan
- [ecommerce-nodejs-mongodb](https://github.com/ahmed-muhamad/ecommerce-nodejs-mongodb): online store with customer and admin roles
- [clinic-management-system](https://github.com/ahmed-muhamad/clinic-management-system): clinic system on a normalised SQL Server database
- [smart-hydroponic-app](https://github.com/ahmed-muhamad/smart-hydroponic-app): Flutter app for monitoring and controlling a hydroponic system (case study)
- [library-management-system-java](https://github.com/ahmed-muhamad/library-management-system-java), [student-grade-manager-qt](https://github.com/ahmed-muhamad/student-grade-manager-qt), [crime-investigation-system-cpp](https://github.com/ahmed-muhamad/crime-investigation-system-cpp): early programming and data structures projects

**AI, data and signal processing**

- [garbage-classification-cnn](https://github.com/ahmed-muhamad/garbage-classification-cnn): CNN waste classifier reaching 97.3% test accuracy, compared with ResNet50
- [diabetes-prediction-data-mining](https://github.com/ahmed-muhamad/diabetes-prediction-data-mining): preprocessing, association rules, clustering and classification on clinical data
- [code11-barcode-reader](https://github.com/ahmed-muhamad/code11-barcode-reader): barcode reading under noise, blur and interference with classical computer vision
- [musical-notes-signal-processing](https://github.com/ahmed-muhamad/musical-notes-signal-processing): note synthesis, FFT analysis and Butterworth filtering

**Research**

- [fsm-smart-home-automation-paper](https://github.com/ahmed-muhamad/fsm-smart-home-automation-paper): paper comparing finite state machines with rule-based, fuzzy and machine-learning control for smart homes
