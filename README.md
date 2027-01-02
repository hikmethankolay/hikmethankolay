<!-- Header --> <p align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1f4e79&height=170&section=header&text=Hikmethan%20Kolay&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Computer%20Engineering%20%C2%B7%20RISC-V%20and%20FPGA%20%C2%B7%20Backend%20%C2%B7%20AI%20Data&descSize=16&descAlignY=58" alt="Hikmethan Kolay: Computer Engineering, RISC-V and FPGA, Backend, AI Data" width="100%" /> </p> <p align="center"> <a href="https://github.com/hikmethankolay/Timur-RV32IMAFC"> <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=620&lines=I+built+a+RISC-V+microcontroller+from+scratch;Backend+developer+%E2%80%94+Java+%26+Spring+Boot;Preparing+data+for+AI+models;Open+to+software%2C+AI+and+embedded+roles" alt="I built a RISC-V microcontroller from scratch. Backend developer, Java and Spring Boot. Preparing data for AI models. Open to software, AI and embedded roles." /> </a> </p> <p align="center"> <a href="https://www.linkedin.com/in/hikmethan-kolay/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> <a href="mailto:hikmethan.kolay@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://x.com/Hikmethan_Kolay"><img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" alt="X" /></a> <a href="https://www.instagram.com/hikmethan.kolay/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" /></a> <img src="https://visitor-badge.laobi.icu/badge?page_id=hikmethankolay.hikmethankolay&left_text=Profile%20views&left_color=%23555555&right_color=%231f4e79" alt="Profile views" /> </p>

## 👋 About me

I'm a fourth-year computer engineering student at Recep Tayyip Erdoğan University in Rize, Turkey. I work across the stack, from the hardware up: I designed a RISC-V processor that runs C on an FPGA, built REST backends for two TÜBİTAK-funded projects, and train and prepare data for AI models.

```verilog
module hikmethan_kolay;
    localparam LOCATION    = "Rize, Turkey";
    localparam DEGREE      = "B.S. Computer Engineering, RTEU (expected 2027)";
    localparam EXCHANGE    = "Erasmus+, Bialystok University of Technology, 2026";
    localparam FOCUS       = "RISC-V | FPGA | Backend | AI data";
    localparam SPEAKS      = "Turkish, English";
    localparam LOOKING_FOR = "Software, AI or embedded engineering roles";
endmodule
```

- 🔭 **Working on:** data infrastructure for model training in a TÜBİTAK 1001 research project
- 🌱 **Learning by building:** [Kagan](https://github.com/hikmethankolay/kagan-os), a UNIX-like operating system written from scratch
- 💬 **Ask me about:** CPU pipelines, AMBA buses, FPGA timing, Spring Boot APIs
- 📫 **Reach me:** [hikmethan.kolay@gmail.com](mailto:hikmethan.kolay@gmail.com)

## 🚀 Featured projects

**[Timur-RV32IMAFC](https://github.com/hikmethankolay/Timur-RV32IMAFC)**: a complete RISC-V microcontroller written from scratch in Verilog

<p align="center">
  <a href="https://github.com/hikmethankolay/Timur-RV32IMAFC">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hikmethankolay/Timur-RV32IMAFC/main/docs/diagrams/soc-dark.svg" />
      <img src="https://raw.githubusercontent.com/hikmethankolay/Timur-RV32IMAFC/main/docs/diagrams/soc.svg" width="760" alt="Block diagram of the Timur SoC: CPU core with floating point, caches, AHB-Lite bus with four masters, ROM, RAM, SDRAM, VGA, JTAG debugger, and an APB bridge to the peripherals" />
    </picture>
  </a>
</p>

- Five-stage pipelined **RV32IMAFC** CPU with bit manipulation, hardware floating point, branch prediction, user mode and memory protection
- **2.99 CoreMark/MHz** in simulation; meets timing at **75 MHz** for a Terasic DE10-Lite (Intel MAX 10)
- 16 KB instruction and data caches in front of 64 MB SDRAM, a two-channel DMA engine, and **720p VGA** in 256 colours
- Runs real C (GCC + newlib-nano), loaded by its own boot loader over UART, SPI flash or SD card, and debugged with GDB over JTAG
- **76 testbenches** checked against a Python reference model, plus all 361 official RISC-V certification tests and 146 riscv-formal checks
- An earlier version (RV32IMC, 50 MHz) ran on the real board; the new one is verified in simulation so far

**[spring-boot-backend-template](https://github.com/hikmethankolay/spring-boot-backend-template)**: a secure, tested starting point for Spring Boot REST backends

<p align="center">
  <a href="https://github.com/hikmethankolay/spring-boot-backend-template"><img src="https://raw.githubusercontent.com/hikmethankolay/spring-boot-backend-template/main/docs/public/demo.svg" width="560" alt="Terminal demo: setup, dev and smoke-test scripts start the backend and exercise sign-up, login, notes and account deletion" /></a>
</p>

- Auth already done: JWTs with rotating refresh tokens and reuse detection, **passkeys**, **two-factor authentication**, GitHub and Google login, device sessions, lockout and rate limiting
- Production defaults: Redis caching, an email outbox with retries, metrics, alerts, a Grafana dashboard and tracing
- **600+ tests**, 280 of them against real PostgreSQL, Redis and S3-compatible containers, plus architecture rules, mutation testing, a k6 load test and an image vulnerability scan in CI
- Signed multi-arch Docker images with an SBOM; Kubernetes manifests pass the `restricted` Pod Security Standard
- Built with Spring Boot 4.2, Java 25, PostgreSQL 19 and Redis 8

**[Kagan](https://github.com/hikmethankolay/kagan-os)**: a small UNIX-like OS in C and assembly for 64-bit x86 (UEFI, multicore, NVMe), with planned RV64 and AArch64 ports *(pre-alpha: designed and planned, does not boot yet)*

<details>
<summary><b>More projects</b></summary>
<br>

- [8-bit computer in VHDL](https://github.com/hikmethankolay/8-bit-computer-with-vhdl): CPU, ALU, control unit and memories with a testbench
- [Conway's Game of Life](https://github.com/hikmethankolay/conways-game-of-life)

</details>

## 💼 Experience

| Role | Where | When |
|---|---|---|
| **Intern Researcher**, TÜBİTAK 1001 research project: data collection, quality and infrastructure for model training | Recep Tayyip Erdoğan University | 08/2025 – 02/2026, 08/2026 – now |
| **AI Intern**: AI model training and data preparation in an agile team | Renewasoft Energy and Software Inc. | 07/2026 – 08/2026 |
| **Intern Researcher**, TÜBİTAK 2247-C STAR program: sole backend developer, REST APIs in Java and Spring Boot | Recep Tayyip Erdoğan University | 02/2025 – 08/2025 |

## 🛠️ Tech stack

**Software**

<p>
  <img src="https://skillicons.dev/icons?i=c,cpp,java,js,py,spring,nodejs,express,react,mysql,postgres&perline=11" alt="C, C++, Java, JavaScript, Python, Spring Boot, Node.js, Express, React, MySQL, PostgreSQL" />
</p>

**Hardware**

<p>
  <img src="https://skillicons.dev/icons?i=verilog" alt="Verilog" height="48" />
  <img src="https://img.shields.io/badge/SystemVerilog-B5179E?style=for-the-badge" alt="SystemVerilog" />
  <img src="https://img.shields.io/badge/VHDL-008080?style=for-the-badge" alt="VHDL" />
  <img src="https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white" alt="RISC-V" />
  <img src="https://img.shields.io/badge/Quartus_Prime-0071C5?style=for-the-badge&logo=intel&logoColor=white" alt="Quartus Prime" />
  <img src="https://img.shields.io/badge/Vivado-ED1C24?style=for-the-badge&logo=amd&logoColor=white" alt="Vivado" />
  <img src="https://img.shields.io/badge/ModelSim-1C3F94?style=for-the-badge" alt="ModelSim" />
</p>

**Tools**

<p>
  <img src="https://skillicons.dev/icons?i=git,docker,linux,cmake,maven&perline=5" alt="Git, Docker, Linux, CMake, Maven" />
  <img src="https://img.shields.io/badge/JUnit-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit" />
  <img src="https://img.shields.io/badge/GoogleTest-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="GoogleTest" />
</p>

<details>
<summary><b>🎓 Education and 🏆 awards</b></summary>
<br>

**Education**
- B.S. in Computer Engineering, Recep Tayyip Erdoğan University, Rize (2022 – 2027, expected)
- Erasmus+ exchange semester, Politechnika Białostocka, Białystok, Poland (02/2026 – 07/2026)

**Awards and activities**
- TÜBİTAK 2209-A research project grant (2024)
- Teknofest 2024 finalist, Technology for Humanity (2024)
- Board member, Society of Artificial Intelligence and Cyber Security, RTEÜ (2025 – present)
- Member, Society of Computer Engineers, RTEÜ (2023 – present)

</details>

## 📊 GitHub stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-hikmethan-kolays-projects.vercel.app/api?username=hikmethankolay&show_icons=true&hide_border=true&count_private=true&hide_rank=true&exclude_repo=github-readme-stats&theme=github_dark" />
    <img height="170" src="https://github-readme-stats-hikmethan-kolays-projects.vercel.app/api?username=hikmethankolay&show_icons=true&hide_border=true&count_private=true&hide_rank=true&exclude_repo=github-readme-stats" alt="GitHub stats" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=hikmethankolay&theme=github_dark" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=hikmethankolay&theme=github" width="100%" alt="Profile summary with a graph of my GitHub contributions over the last year" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hikmethankolay/hikmethankolay/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/hikmethankolay/hikmethankolay/output/github-contribution-grid-snake.svg" alt="Snake eating my GitHub contribution grid" />
  </picture>
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f4e79,100:0d1117&height=110&section=footer" alt="" width="100%" />
</p>
