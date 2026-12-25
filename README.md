<div align="center"><a href="https://github.com/hassanbassam2005">
  <img src="https://capsule-render.vercel.app/api?type=venom&height=190&color=0:0D1117,45:14243A,100:1F6FEB&text=Hassan%20Bassam&fontColor=FFFFFF&fontSize=48&fontAlignY=42&desc=COMPUTER%20ENGINEERING%20%7C%20SYSTEMS%20%7C%20NETWORKING&descAlignY=63&descSize=14" width="100%" alt="Hassan Bassam — Computer Engineering"/>
</a>
<a href="https://github.com/hassanbassam2005">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=720&lines=Engineering+systems+from+the+inside+out.;C%2B%2B+%7C+Networking+%7C+Embedded+Systems;Connecting+software+with+hardware." alt="Profile tagline"/>
</a>


<a href="https://github.com/hassanbassam2005?tab=repositories"><img src="https://img.shields.io/badge/SELECTED_PROJECTS-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Selected projects"/></a>
<a href="https://github.com/hassanbassam2005"><img src="https://img.shields.io/badge/GITHUB-161B22?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</div>01 / Engineering Profile
I am a Computer Engineering student and C++ developer focused on the interaction between software, operating systems, networks, and hardware.

My primary interests are systems programming, network engineering, embedded systems, computer architecture, and performance-oriented software. I am particularly interested in understanding how software behaves beneath its abstractions: how data moves through a system, how resources are managed, where bottlenecks emerge, and how hardware constraints influence software design.

Alongside systems development, I build web applications and API-driven products. This experience gives me a broader perspective on turning low-level capabilities into usable, maintainable software.

My approach is engineering-led:
Understand the underlying mechanism. Design the architecture. Implement it. Measure its behavior. Refine the result.

I have independently studied C++ and software engineering through books, technical documentation, and research papers, including 50+ books and research papers related to C++ and software engineering.
02 / Technical Domains
<table>
<tr>
<td width="50%" valign="top">SYSTEMS & C++
Focus: Software close to the operating system and machine.
- Modern C++17 / C++20
- STL, RAII, and resource ownership
- Templates and compile-time programming
- Data structures and algorithms
- Multithreading and concurrency
- Profiling and instrumentation
- Windows system APIs
- CMake and build systems
- Performance-oriented architecture
</td>
<td width="50%" valign="top">NETWORK ENGINEERING
Focus: Network behavior, packet processing, and telemetry.
- Ethernet and IP packet structure
- TCP, UDP, and ICMP
- Packet capture with Npcap
- Packet parsing and flow identification
- Process-to-network association
- Traffic statistics and telemetry
- Network monitoring architecture
- Network security concepts
</td>
</tr>
<tr>
<td width="50%" valign="top">HARDWARE & EMBEDDED
Focus: Digital systems and software/hardware interaction.
- ESP32-based development
- Embedded systems and IoT
- Digital logic and 74xx ICs
- Hardware packet-filtering concepts
- Embedded telemetry
- Hardware/software pipelines
- Computer architecture fundamentals
</td>
<td width="50%" valign="top">SOFTWARE & PRODUCT DEVELOPMENT
Focus: Building usable applications around reliable systems.
- React and JavaScript
- API integration
- Responsive application interfaces
- E-commerce and Shopify
- Booking and landing-page systems
- Analytics and marketing integrations
</td>
</tr>
</table>03 / Selected Engineering Projects
NVM — Network Visual Monitor

C++20 Qt Npcap WinAPI

A Windows network-monitoring application designed to inspect traffic at the packet level and develop visibility into application network activity.

Architecture
```mermaid
flowchart TD
    A[Network Interface] --> B[Npcap Capture]
    B --> C[Packet Processing]
    C --> D[Ring Buffer]
    D --> E[Packet Parsing]
    E --> F[Flow Identification]
    F --> G[Process Association]
    G --> H[Network Telemetry]
    H --> I[Qt Interface]
```
Engineering areas
- Packet capture and parsing
- TCP/UDP flow identification
- Producer/consumer processing architecture
- Buffered packet handling
- Process association and traffic telemetry
- Separation of capture, analysis, and presentation layers
Hardware Packet Filter

ESP32 74xx Logic Digital Systems

A hardware/software prototype exploring how filtering and priority decisions can be represented through digital logic and connected to a microcontroller-based control layer.
```mermaid
flowchart LR
    A[Input Signals] --> B[Combinational Logic]
    B --> C[Decision Logic]
    C --> D[Register / State]
    D --> E[ESP32 Telemetry]
```
Engineering areas
- Boolean logic and digital decision-making
- Logic IC integration
- Microcontroller interfacing
- Hardware/software signal flow
QR Code — C++ Library

C++ Encoding CLI PNG

A C++ implementation focused on the QR-code generation pipeline, from input data through encoding and matrix construction to output.
```mermaid
flowchart TD
    A[Input Data] --> B[Encoding Pipeline]
    B --> C[QR Matrix]
    C --> D[Terminal Rendering]
    C --> E[PNG Export]
```
The project emphasizes understanding the underlying encoding process rather than treating QR generation as a black-box operation.
MetaKit

C++ Templates Compile-Time Programming

A header-only C++ project exploring reusable template utilities and compile-time techniques.

Focus areas
- Type-oriented programming
- Template abstractions
- Compile-time logic
- Reusable library interfaces
C++ Profiler / Tracer
C++ Instrumentation Performance Analysis

A lightweight profiling and tracing project focused on collecting execution-timing information and exporting trace data for inspection.
```mermaid
flowchart LR
    A[Program Execution] --> B[Instrumentation]
    B --> C[Timing Events]
    C --> D[Trace Output]
    D --> E[Performance Analysis]
```
Web & Product Development
React JavaScript Shopify APIs

Development of web applications and digital products, including e-commerce experiences, booking systems, landing pages, and API-connected interfaces.

The focus is on connecting the user interface with the services and data behind it: integrations, analytics, and business workflows.
04 / Engineering Perspective
My interests sit at the intersection of three engineering layers:
```mermaid
flowchart TB
    subgraph S["SOFTWARE"]
      A[C++]
      B[Operating Systems]
      C[Systems Architecture]
    end
    subgraph N["NETWORKS"]
      D[Protocols]
      E[Packet Processing]
      F[Telemetry]
    end
    subgraph H["HARDWARE"]
      G[Digital Logic]
      I[Embedded Systems]
      J[Computer Architecture]
    end
    S --- N
    N --- H
    H --- S
    K((Hardware / Software Co-design))
    S --> K
    N --> K
    H --> K
```
Areas I intend to explore further:
- Systems programming and operating systems
- Network engineering and security
- Embedded systems and IoT
- Computer architecture
- Performance engineering
- Low-level software design
- Hardware/software co-design
- Engineering and manufacturing systems
05 / Tools & Technologies
<div align="center">LANGUAGES
<img src="https://skillicons.dev/icons?i=cpp,c,python,js" alt="C++, C, Python, JavaScript"/>
SYSTEMS & DEVELOPMENT
<img src="https://skillicons.dev/icons?i=cmake,git,github,visualstudio,qt,linux" alt="CMake, Git, GitHub, Visual Studio, Qt, Linux"/>
APPLICATION DEVELOPMENT
<img src="https://skillicons.dev/icons?i=react,tailwind,nodejs,shopify" alt="React, Tailwind, Node.js, Shopify"/>
HARDWARE
<img src="https://skillicons.dev/icons?i=arduino" alt="Arduino"/></div>06 / Engineering Principles
I evaluate engineering work through a set of practical questions:
Principle	Engineering question
Correctness	Does the system behave as specified?
Architecture	Are responsibilities and interfaces clearly separated?
Resource management	Are memory, threads, and system resources handled safely?
Performance	What are the actual bottlenecks, and how are they measured?
Reliability	How does the system behave under failure and unexpected input?
Maintainability	Can the design evolve without unnecessary complexity?
I am interested in more than making software work under ideal conditions. I want to understand its behavior, constraints, failure modes, and trade-offs.
07 / Current Engineering Direction
My current direction is to deepen my foundations in C++, systems programming, networking, and embedded development, while connecting these disciplines through practical engineering projects.
```mermaid
flowchart TD
    A[C++ Foundations] --> B[Systems Programming]
    B --> C[Operating Systems & Concurrency]
    C --> D[Network Engineering]
    D --> E[Packet Processing & Telemetry]
    E --> F[Embedded Systems]
    F --> G[Hardware / Software Co-design]
```
The objective is to develop a strong understanding of how computing systems operate across software and hardware boundaries.
08 / GitHub Activity
<div align="center"><img height="165" src="https://github-readme-stats.vercel.app/api?username=hassanbassam2005&show_icons=true&hide_border=true&theme=github_dark&rank_icon=github" alt="GitHub statistics"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hassanbassam2005&layout=compact&hide_border=true&theme=github_dark" alt="Most used languages"/>


<img src="https://github-readme-streak-stats.herokuapp.com/?user=hassanbassam2005&theme=github-dark-blue&hide_border=true" alt="GitHub contribution streak"/>


<img src="https://github-readme-activity-graph.vercel.app/graph?username=hassanbassam2005&theme=github-compact&hide_border=true" width="95%" alt="GitHub activity graph"/></div><div align="center">BUILD · UNDERSTAND · MEASURE · REFINE
<a href="https://github.com/hassanbassam2005">
  <img src="https://img.shields.io/badge/Explore_My_GitHub-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Explore my GitHub"/>
</a>


<sub>Computer Engineering · Systems Development · Hardware / Software Interaction</sub>
</div>
