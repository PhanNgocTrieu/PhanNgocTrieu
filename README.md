<h1 align="center">Hi, I'm Phan Ngoc Trieu 👋</h1>

<p align="center">
  <b>Senior Embedded Software Engineer</b> · C/C++ · Embedded Linux · Automotive · Connectivity (USB / Bluetooth / Wi-Fi)<br/>
  Da Nang, Vietnam
</p>

<p align="center">
  <a href="mailto:pntrieu200799@gmail.com"><img src="https://img.shields.io/badge/Email-pntrieu200799%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/PhanNgocTrieu"><img src="https://img.shields.io/github/followers/PhanNgocTrieu?label=GitHub&logo=github&style=flat" alt="GitHub"/></a>
  <a href="https://www.facebook.com/trieu.phanngoc.31/"><img src="https://img.shields.io/badge/Facebook-trieu.phanngoc.31-1877F2?logo=facebook&logoColor=white" alt="Facebook"/></a>
</p>

---

## About me

- 🚗 Embedded software engineer with an **automotive** background — infotainment / head-unit connectivity on **Embedded Linux**.
- 🔌 Currently at **FPT Software** working on **USB** features: USB networking, out-of-band pairing over USB/Bluetooth, testing on QEMU, Raspberry Pi 4 and Telechips EVBs.
- 🛠️ I like building **tools that measure things** — throughput, latency, integrity — instead of guessing.
- 🌐 I also build **websites** (Next.js / React / TypeScript) for small businesses and communities.
- 📚 Always studying: Linux device drivers, AUTOSAR-style architecture, low-latency C++, DSA.

**Experience**

| Period | Company | Role |
| ------ | ------- | ---- |
| 2026 – now | FPT Software, Da Nang | Senior Embedded Software Engineer |
| 2025 – 2026 | Freelance | Web developer |
| 2024 – 2025 | LG Electronics Development Vietnam | Embedded Software Engineer |
| 2021 – 2024 | FPT Software, Da Nang | Embedded Software Engineer |

🎓 B.Eng. Electronics & Telecommunications — Da Nang University of Science and Technology

---

## 🧰 Tech stack

**Languages**
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++17%2F20-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)

**Embedded & systems**
![Linux](https://img.shields.io/badge/Embedded_Linux-FCC624?logo=linux&logoColor=black)
![Yocto](https://img.shields.io/badge/Yocto-1E90FF)
![Qt](https://img.shields.io/badge/Qt_6_%2F_QML-41CD52?logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-E7352C?logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?logo=qemu&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?logo=raspberrypi&logoColor=white)

**Connectivity:** USB (gadget / FunctionFS / NCM), Bluetooth Classic & BLE (BlueZ), Wi-Fi, Ethernet, D-Bus

**Web**
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Sanity](https://img.shields.io/badge/Sanity_CMS-F03E2F?logo=sanity&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## 🚀 Featured projects

### Embedded & systems

| Project | Description | Stack |
| ------- | ----------- | ----- |
| [**conn-tools**](https://github.com/PhanNgocTrieu/conn-tools) | **Connectivity Test Tool (CTT)** — measures throughput, latency and data integrity between an embedded Linux board and a PC over Bluetooth Classic, BLE, Wi-Fi, Ethernet and USB. Seq + CRC32 on every block, p50/p95/p99 RTT, JSON/CSV/JUnit/HTML reports. | C++17 · Python |
| [**usb-network**](https://github.com/PhanNgocTrieu/usb-network) | Two Linux daemons that bring up a USB network link when a whitelisted device is plugged in — the control path a head unit needs for wired CarPlay / Android Auto. Hot-plug via netlink uevents. | C++ · Linux |
| [**smart-parking-vir-esp32**](https://github.com/PhanNgocTrieu/smart-parking-vir-esp32) | **vir-esp32** — a virtual ESP32 on Linux: host-built ESP-IDF firmware talks to a simulation daemon over a socket, with a Qt app to wire virtual parts and watch signals. *(early stage)* | C · ESP-IDF · Qt |
| [**trading-app**](https://github.com/PhanNgocTrieu/trading-app) | Paper-trading desktop app with a layered architecture, SQLite persistence and a Qt Quick UI. | C++17 · Qt 6 QML · SQLite |
| [**uav-flight-link**](https://github.com/PhanNgocTrieu/uav-flight-link) | Simulated drone control + datalink system on Linux, covering modern C++, HAL/driver layering in AUTOSAR style. *(in progress)* | C++ |
| [**mcu-dev**](https://github.com/PhanNgocTrieu/mcu-dev) | Modular USB components shared between a target EVB and a Raspberry Pi 4 lab setup. | C |

### Web

| Project | Description | Stack |
| ------- | ----------- | ----- |
| [**gtek-sites**](https://github.com/PhanNgocTrieu/gtek-sites) | Marketing website for GTek Engineering Inc., a geotechnical consultancy in Winnipeg, Canada — editors update every page through an embedded Sanity Studio. | Next.js 14 · TypeScript · Sanity |
| [**inax**](https://github.com/PhanNgocTrieu/inax) | E-commerce site + admin panel for a building-materials showroom in Da Nang — B2C checkout and B2B quote / deposit flow. | Next.js · TypeScript |
| [**lyric-slide-maker**](https://github.com/PhanNgocTrieu/lyric-slide-maker) | Turns pasted song lyrics into full-screen slides or a downloadable `.pptx`; detects verse/chorus, bilingual VI/EN. No backend. | HTML · CSS · JS |
| [**quiz-sites**](https://github.com/PhanNgocTrieu/quiz-sites) | Bilingual quiz game for group study with Jeopardy-style board and "Golden Bell" modes, timers and saved games. | JavaScript |
| [**music-reference**](https://github.com/PhanNgocTrieu/music-reference) | Static song reference list (key, genre, video, chord-sheet links) for a music team. | Next.js · TypeScript |

---

## 📖 Learning in public

| Repo | What's inside |
| ---- | ------------- |
| [embedded-c](https://github.com/PhanNgocTrieu/embedded-c) | Automotive embedded systems-architect curriculum — STM32 firmware, a teaching RTOS, an AUTOSAR-shaped stack |
| [automotive](https://github.com/PhanNgocTrieu/automotive) | Self-study roadmap toward automotive embedded / firmware engineering |
| [driver-promgramming](https://github.com/PhanNgocTrieu/driver-promgramming) | Linux device driver labs |
| [low-latency](https://github.com/PhanNgocTrieu/low-latency) | Low-latency C++ roadmap with benchmarked projects (p50 / p99 / p99.9) |
| [cpp-dev](https://github.com/PhanNgocTrieu/cpp-dev) | 12-week intermediate → systems C++ track (HTTP server, KV store with WAL) |
| [py-dev](https://github.com/PhanNgocTrieu/py-dev) | Intermediate → advanced Python curriculum |
| [Problem_Solving](https://github.com/PhanNgocTrieu/Problem_Solving) · [DSA](https://github.com/PhanNgocTrieu/DSA) · [neetcode](https://github.com/PhanNgocTrieu/neetcode) | Data structures & algorithms practice in C++ (Codeforces, CSES, LeetCode/NeetCode) |

---

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=PhanNgocTrieu&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=PhanNgocTrieu&layout=compact&hide_border=true&langs_count=8" alt="Top languages"/>
</p>

---

<p align="center">
  💬 Open to collaboration on embedded Linux, connectivity and C++ tooling — feel free to reach out by email.
</p>
