<div align="center">

<img src="assets/banner.png" alt="GTR · Precision Vector Banner" width="100%">

<br/><br/>

[![GitHub Followers](https://img.shields.io/github/followers/gtr868?style=flat-square&logo=github&label=Followers&color=1E354D)](https://github.com/gtr868?tab=followers)
[![GitHub Stars](https://img.shields.io/github/stars/gtr868?affiliations=OWNER&style=flat-square&logo=github&label=Stars&color=E5A93C)](https://github.com/gtr868?tab=repositories)
[![Flagship Repo](https://img.shields.io/badge/Flagship-esp32--p4--ai--agent-6C48E6?style=flat-square&logo=espressif&logoColor=white)](https://github.com/gtr868/esp32-p4-ai-agent)
[![FPGA RL Repo](https://img.shields.io/badge/FPGA%20RL-fpga--helicopter--rl-0071C5?style=flat-square)](https://github.com/gtr868/fpga-helicopter-rl)
[![Open Source](https://img.shields.io/badge/Open%20Source-MIT%20License-1C8A4E?style=flat-square)](https://github.com/gtr868/esp32-p4-ai-agent/blob/main/LICENSE)

**Building hardware that thinks, sees, and acts — from bare-metal silicon to local LLMs.**  
*专注软硬协同工程：从嵌入式底层驱动 / FPGA 硬件逻辑，到多模态边缘 AI Agent 与端侧大模型微调。*

</div>

---

### Core Engineering Pillars · 核心技术方向

| Embedded & MCU | FPGA & Hardware Logic | Edge AI & Local LLMs | Host Systems & UI |
| :--- | :--- | :--- | :--- |
| **ESP32-P4 / S3 / C6**, **STM32** | **Cyclone IV (EP4CE10)** RTL | **LoRA SFT + DPO** Fine-Tuning | **LVGL** Embedded GUI (10.1" MIPI) |
| ESP-IDF, FreeRTOS, HAL/LL | Hardware RL Inference & HDMI | **Ollama / llama.cpp** (`Q4_K_M`) | **Python** Async Agent Gateways |
| MIPI-DSI / CSI, I2S, USB Host, RMII | SPI / UART / Flash Boot & Peripherals | Multimodal Vision + Voice Pipelines | Cross-Device Automation (PC / ADB / HDC) |

---

### Featured Open-Source Projects · 开源代表作

<table>
  <tr>
    <td width="46%" valign="middle" align="center">
      <a href="https://github.com/gtr868/esp32-p4-ai-agent">
        <img src="assets/p4-agent-preview.png" alt="ESP32-P4 AI Agent 10.1-inch LVGL UI" width="100%">
      </a>
    </td>
    <td width="54%" valign="middle">
      <h3><a href="https://github.com/gtr868/esp32-p4-ai-agent">esp32-p4-ai-agent (P4-Jarvis)</a></h3>
      <p>
        <b>Full-Stack Multimodal Desktop AI Companion</b> built on Waveshare <b>ESP32-P4-WIFI6-DEV-KIT</b> (10.1" MIPI-DSI touchscreen + OV5647 MIPI-CSI + ES8311 full-duplex audio), paired with a Python multi-engine AI Agent gateway and a self-fine-tuned <b>Qwen2.5-7B LoRA (SFT + DPO)</b> local model.
      </p>
      <ul>
        <li><b>537–659 ms TTFA</b> single-request streaming voice pipeline (Chunked Binary TLV)</li>
        <li><b>iOS 18 Liquid Glass OS</b> + AIDA64 RTX telemetry sub-screen + FreeRTOS Dual-Core Profiler &amp; Crash Blackbox</li>
        <li><b>~50 tok/s</b> offline <code>xiaop-7b</code> LoRA (SFT+DPO) + on-device ESP-WHO Face AI &amp; ESP-SR WakeNet9</li>
        <li>Dual-layer <b>MCP Server</b> (20 on-device + 6 host tools) + verified ESP32-S3 passive 4G LTE RF radar</li>
      </ul>
      <p>
        <a href="https://github.com/gtr868/esp32-p4-ai-agent"><img src="https://img.shields.io/github/stars/gtr868/esp32-p4-ai-agent?style=flat-square&logo=github&color=E5A93C" alt="Stars"></a>
        <a href="https://github.com/gtr868/esp32-p4-ai-agent/actions/workflows/ci.yml"><img src="https://github.com/gtr868/esp32-p4-ai-agent/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
        <a href="https://github.com/gtr868/esp32-p4-ai-agent/releases"><img src="https://img.shields.io/github/v/tag/gtr868/esp32-p4-ai-agent?style=flat-square&label=Release&color=6C48E6" alt="Release"></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="middle" align="center">
      <a href="https://github.com/gtr868/fpga-helicopter-rl">
        <img src="https://raw.githubusercontent.com/gtr868/fpga-helicopter-rl/main/docs/assets/demo_hard_v4a.gif" alt="EP4CE10 Pure On-Chip Q2.14 PPO Helicopter RL Demo" width="100%">
      </a>
    </td>
    <td width="54%" valign="middle">
      <h3><a href="https://github.com/gtr868/fpga-helicopter-rl">fpga-helicopter-rl (Pure On-Chip FPGA RL)</a></h3>
      <p>
        <b>Zero-DuPont-Wire On-Chip Reinforcement Learning System</b> on an Altera Cyclone IV <b>EP4CE10F17C8</b> FPGA — integrating a real-time 720×480 HDMI game engine, <b>Q2.14 fixed-point PPO neural network</b>, 60 Hz bidirectional USB-UART telemetry, and W25Q16 Flash standalone boot.
      </p>
      <ul>
        <li><b>54.6 μs inference</b> (1,474 cycles @ 27 MHz, <code>0.33%</code> frame budget) via serial-MAC <code>10→32→32→2</code> Q2.14 MLP + 257-entry <code>tanh</code> LUT</li>
        <li><b>Zero safety guardrails</b>: <code>100%</code> EASY / <code>100%</code> NORMAL / <b><code>94%</code> HARD (80 px)</b> across 100 FPGA LFSR routes (<code>10,000/10,000</code> endurance on seed <code>0x1ACE</code>)</li>
        <li><b>8,300 FPS/core</b> bit-exact Python-to-Verilog PPO environment with lookahead reward shaping (zero Sim-to-Real gap)</li>
        <li>Open-source <b>60 Hz PC telemetry mirror</b> (altitude/corridor &amp; velocity/throttle waveforms + remote buzzer mute) &amp; prebuilt Windows EXE / <code>.jic</code> Flash firmware</li>
      </ul>
      <p>
        <a href="https://github.com/gtr868/fpga-helicopter-rl"><img src="https://img.shields.io/github/stars/gtr868/fpga-helicopter-rl?style=flat-square&logo=github&color=E5A93C" alt="Stars"></a>
        <a href="https://github.com/gtr868/fpga-helicopter-rl"><img src="https://img.shields.io/badge/EP4CE10-Q2.14%20Pure--NN-0071C5?style=flat-square" alt="EP4CE10 Q2.14"></a>
        <a href="https://github.com/gtr868/fpga-helicopter-rl/releases"><img src="https://img.shields.io/github/v/tag/gtr868/fpga-helicopter-rl?style=flat-square&label=Release&color=6C48E6" alt="Release"></a>
      </p>
    </td>
  </tr>
</table>

---

### Tech Stack · 技术栈

**Languages**  
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog%20HDL-1E354D?style=flat-square)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Shell](https://img.shields.io/badge/Shell%20%2F%20PowerShell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Hardware & Embedded**  
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-E7352C?style=flat-square&logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2D7D46?style=flat-square)
![LVGL](https://img.shields.io/badge/LVGL-00979D?style=flat-square)
![FPGA](https://img.shields.io/badge/Altera%20FPGA-0071C5?style=flat-square)
![ROS](https://img.shields.io/badge/ROS-22314E?style=flat-square&logo=ros&logoColor=white)

**AI, Edge ML & Tooling**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-111827?style=flat-square&logo=ollama&logoColor=white)
![LLaMA-Factory](https://img.shields.io/badge/LLaMA--Factory%20LoRA-7B61FF?style=flat-square)
![ONNX](https://img.shields.io/badge/ONNX%20%2F%20sherpa--onnx-005CED?style=flat-square&logo=onnx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Currently Exploring · 近期探索方向

* **Next-Gen ESP32-P4 Multimodal Hardware**: Low-latency streaming voice/vision pipelines, hardware ISP tuning, and clean LVGL UX design.
* **Compact Local Models for Edge Devices**: Knowledge distillation, SFT + DPO preference alignment, and `GGUF` quantization for reliable tool-calling on consumer GPUs.
* **Hardware-Accelerated Control & RL**: Bringing reinforcement learning policies and real-time control loops directly onto FPGA & MCU silicon.

---

<div align="center">
  <sub><b>PRECISION VECTOR · GTR</b> — Clean Silicon, Sharp Software, Real-World Impact.</sub>
</div>
