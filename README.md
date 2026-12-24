<div align="center">

# Hi, I'm Antony Jose 👋

### Edge AI & Computer Vision Engineer · Federated Learning & AI Security · Embedded Systems, VLSI & ISO C11

[![Portfolio](https://img.shields.io/badge/Interactive%20Portfolio-antonyjose681.github.io-0EA5E9?style=for-the-badge&logo=vercel&logoColor=white)](https://antonyjose681.github.io)
[![Email](https://img.shields.io/badge/Email-antonyjose681%40gmail.com-10B981?style=for-the-badge&logo=gmail&logoColor=white)](mailto:antonyjose681@gmail.com)
[![Location](https://img.shields.io/badge/Location-Kerala%2C%20India-6366F1?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

### About Me

I am an **M.Tech VLSI & Embedded Systems** graduate from **Govt. Model Engineering College (MEC), Thrikkakara** and a **B.Tech Electronics & Communication Engineering** graduate from **College of Engineering Poonjar**. I engineer deterministic, hardware-close AI and systems software — spanning **NPU/GPU/MCU Computer Vision**, **physical multi-board Federated Learning & AI Security**, **bare-metal STM32H7 & PIC firmware**, **Verilog RTL / low-power VLSI**, and **CI-tested POSIX Linux tools in strict ISO C11**.

- **Edge AI & Computer Vision:** Rockchip RK3588 6-TOPS NPU (`YOLOv8n` Modified ONNX -> INT8 RKNN-Toolkit2 + RTSP), Quectel EVB-G5 ARM64 offline biometric authentication (`FaceNet-512` + anti-spoofing, TFLite GPU), STM32H743II TinyML CNN + TF-Luna LiDAR ADAS, Android CameraX + TFLite multi-model detection, and AES-128-CBC / Fernet encrypted biometric pipelines.
- **Federated Learning & Edge AI Security:** Physical multi-board clusters (`NVIDIA Jetson Orin Nano`, `Vicharak AXON RK3588`, `Raspberry Pi 5`) running `Flower`, `NVIDIA FLARE`, `PyTorch Geometric` GNN-NIDS, Byzantine-resilient `FedSAG`, pure-NumPy 5-protocol IoT NIDS/IPS (`Wi-Fi / BLE / Zigbee / LoRaWAN / Thread`) with `mTLS 1.3`, and zero-edge-overhead `FedUndo` surgical federated unlearning.
- **Embedded Firmware, VLSI & Linux C11:** Bare-metal C (`STM32H7`, `PIC18F4580`, `PIC16F877A`, 250 kbps CAN Bus, I²C, SPI, UART, EEPROM), Verilog HDL FSMs in Xilinx Vivado, Memristor-LECTOR low-power CMOS design, and modular ISO C11 POSIX systems (`mini-shell`, RFC 1350 TFTP, C-subset lexer, PTY test suites, GitHub Actions CI).

---

### Verified Engineering Benchmarks

| Domain | Verified Hardware / Benchmark Outcome |
|---|---|
| **Federated Unlearning (`FedUndo`)** | **99.98% -> 0.048%** backdoor ASR cut (**27.6x faster**: 13.4 s vs 370.6 s retrain, **0 MB** edge cost on 5-node Jetson + AXON cluster) |
| **Multi-Protocol IoT FL NIDS/IPS** | **96.41%** unseen accuracy (+20.76% F1), **14/14** live hardware attacks blocked (**0% FP**), **46.5 MB RAM** pure NumPy (**<=3.0 s** immunity) |
| **On-MCU Edge Vision (STM32H7)** | **98.42%** test accuracy & **0.99** macro F1 inside a **<512 KB** TFLite CNN on 480 MHz Cortex-M7 + TF-Luna 8 m LiDAR |
| **Low-Power VLSI (CMOS + LECTOR)** | **-78.6%** total power (`7.74 pW`), **-87.5%** delay (`5.02 ns`), and **-97.3%** PDP vs conventional CMOS TGFA |

---

### Featured Projects & Technical Case Studies

#### Computer Vision & Edge AI (12-Slide Technical Case Studies)
| Project | Target Hardware & Stack | Verified Highlights | Presentation |
|---|---|---|---|
| [**yolov8n-npu-deployment-axon-rk3588**](https://github.com/antonyjose681/yolov8n-npu-deployment-axon-rk3588) | `RK3588 6-TOPS NPU` `YOLOv8n` `ONNX` `RKNN INT8` `RTSP` | Head-stripped static ONNX -> INT8 `640x640` RKNN binary on 3-core Vicharak AXON NPU for live RTSP detection | [12-Slide PDF](https://github.com/antonyjose681/yolov8n-npu-deployment-axon-rk3588/blob/main/ANTONY_YOLOv8n_AXON_NPU_RK3588_Portfolio.pdf) |
| [**biometric-face-recognition-quectel-edge**](https://github.com/antonyjose681/biometric-face-recognition-quectel-edge) | `Quectel EVB-G5 ARM64` `FaceNet-512` `TFLite GPU` `Kotlin` | **29.3 ms** GPU/DSP inference (**3.96x** vs CPU), **95.6% F1**, **0.0008% FAR** audit, 100% offline with anti-spoofing | [12-Slide PDF](https://github.com/antonyjose681/biometric-face-recognition-quectel-edge/blob/main/ANTONY_Biometric_Face_Recognition_Quectel_Portfolio.pdf) |
| [**driver-drowsiness-collision-avoidance-openmv**](https://github.com/antonyjose681/driver-drowsiness-collision-avoidance-openmv) | `STM32H743II` `OpenMV` `TFLite Micro` `TF-Luna LiDAR` | **98.42%** test accuracy & **0.99 F1** in 131K-param `<512 KB` CNN fused with 1-8 m ToF LiDAR collision warning | [12-Slide PDF](https://github.com/antonyjose681/driver-drowsiness-collision-avoidance-openmv/blob/main/ANTONY_Drowsiness_Detection_ADAS_Portfolio.pdf) |
| [**object-detection-android-tflite**](https://github.com/antonyjose681/object-detection-android-tflite) | `Android` `CameraX` `TFLite` `EfficientDet` `MobileNet SSD` | Live 4-model quantized switching (**60 FPS GPU** MobileNet SSD -> **33.6% mAP** EfficientDet-Lite2) across CPU/GPU/NNAPI | [12-Slide PDF](https://github.com/antonyjose681/object-detection-android-tflite/blob/main/ANTONY_Object_Detection_Android_TFLite_Portfolio.pdf) |
| [**secure-face-recognition-aes-autoencoder**](https://github.com/antonyjose681/secure-face-recognition-aes-autoencoder) | `PyTorch MTCNN` `Keras Autoencoder` `Fernet AES-128` `HMAC` | Privacy-preserving 167K-param autoencoder + dual-factor ID gate + AES-128-CBC / HMAC-SHA256 encrypted storage (**0 raw photos**) | [12-Slide PDF](https://github.com/antonyjose681/secure-face-recognition-aes-autoencoder/blob/main/ANTONY_Secure_Face_Recognition_AES_Portfolio.pdf) |

#### Federated Learning & Edge AI Security (Physical Multi-Board Systems)
| Project | Cluster & Stack | Verified Highlights | Presentation |
|---|---|---|---|
| [**fedundo-surgical-federated-unlearning-edge**](https://github.com/antonyjose681/fedundo-surgical-federated-unlearning-edge) | `3x Jetson Orin Nano` `2x AXON RK3588` `PyTorch` `NVFLARE` | **99.98% -> 0.048%** backdoor ASR cut, **82.26%** clean accuracy retained, **27.6x faster** than retrain, **0 MB** edge overhead | [12-Slide PDF](https://github.com/antonyjose681/fedundo-surgical-federated-unlearning-edge/blob/main/ANTONY_FedUndo_Surgical_Federated_Unlearning_Portfolio.pdf) |
| [**multi-protocol-iot-federated-nids-ips**](https://github.com/antonyjose681/multi-protocol-iot-federated-nids-ips) | `4x AXON` `RPi 5 SX1302` `Pure NumPy` `FedProto` `mTLS 1.3` | Live 6-board Wi-Fi/BLE/Zigbee/LoRaWAN/Thread IPS: **96.41%** unseen acc, **14/14** live blocks, **46.5 MB RAM**, **<=3.0 s** immunity | [12-Slide PDF](https://github.com/antonyjose681/multi-protocol-iot-federated-nids-ips/blob/main/ANTONY_Multi_Protocol_IoT_FL_NIDS_IPS_Portfolio.pdf) |
| [**federated-gnn-nids-flower-nvflare-edge**](https://github.com/antonyjose681/federated-gnn-nids-flower-nvflare-edge) | `Jetson Orin Nano` `AXON` `PyG GCN` `Flower` `NVFLARE` | **99.45%** Non-IID GNN accuracy (+5.25% vs MLP), Byzantine-safe `FedSAG` vs `FedAvg` NaN collapse, **82.8%** less RAM on Flower | [12-Slide PDF](https://github.com/antonyjose681/federated-gnn-nids-flower-nvflare-edge/blob/main/ANTONY_Federated_GNN_NIDS_Flower_NVFLARE_Portfolio.pdf) |

#### Embedded Systems, Firmware & VLSI
| Project | Stack | Highlights |
|---|---|---|
| [**pick-to-light-pic18f4580**](https://github.com/antonyjose681/pick-to-light-pic18f4580) | `PIC18F4580` `CAN Bus` `Embedded C` `Python` | Multi-node warehouse fulfillment over 250 kbps CAN Bus with EEPROM persistence, 16x2 LCD, 7-seg & Python Host GUI |
| [**car-black-box-pic16f877a**](https://github.com/antonyjose681/car-black-box-pic16f877a) | `PIC16F877A` `I2C` `UART` `EEPROM` | Automotive Event Data Recorder with DS1307 RTC, AT24C02 circular logging, ADC speed sensing & UART telemetry |
| [**memristor-cmos-full-adder-lector-vlsi**](https://github.com/antonyjose681/memristor-cmos-full-adder-lector-vlsi) | `VLSI` `CMOS` `Memristor` `LECTOR` | 1-bit TGFA achieving **78.6% lower power** (`7.74 pW`) and **87.5% faster delay** (`5.02 ns`) vs conventional CMOS TGFA |
| [**verilog-uart-protocol-vivado**](https://github.com/antonyjose681/verilog-uart-protocol-vivado) | `Verilog HDL` `Xilinx Vivado` `FSM` | Synthesizable UART TX/RX FSMs with odd/even parity error detection & loopback verification testbench |
| [**rfid-gsm-automated-petrol-pump-pic16f877a**](https://github.com/antonyjose681/rfid-gsm-automated-petrol-pump-pic16f877a) | `PIC16F877A` `RFID` `GSM` `Embedded C` | Automated fuel dispensing controller with RFID auth, 4x4 keypad, 16x2 LCD, relay actuation & GSM alerts |

#### Linux Systems & ISO C11 Engineering
| Project | Stack | Highlights |
|---|---|---|
| [**mini-shell-c**](https://github.com/antonyjose681/mini-shell-c) | `C11` `POSIX` `Linux` `PTY Tests` | Modular POSIX shell with pipelines, I/O redirection, quoting, variable expansion, job control (`fg`/`bg`/`jobs`), signals & CI |
| [**tftp-client-server-c**](https://github.com/antonyjose681/tftp-client-server-c) | `C11` `UDP Sockets` `RFC 1350` | Concurrent TFTP client/server using `fork()` workers, stop-and-wait ARQ & automated integration tests |
| [**lexical-analyzer-c**](https://github.com/antonyjose681/lexical-analyzer-c) | `C11` `CMake` `Compiler` `JSON` | Modular C-subset lexer with literal validation, bracket matching, JSON token output & CI |
| [**arbitrary-precision-calculator**](https://github.com/antonyjose681/arbitrary-precision-calculator) | `C11` `DSA` `CLI/REPL` | Base-10000 doubly-linked-list arbitrary precision decimal calculator with automated tests & CI |
| [**lsb-image-steganography**](https://github.com/antonyjose681/lsb-image-steganography) | `C11` `BMP` `Streaming I/O` | Passcode-protected 24/32-bit BMP LSB steganography CLI with streaming I/O & CI |
| [**mp3-tag-reader-c**](https://github.com/antonyjose681/mp3-tag-reader-c) | `C11` `ID3v1/v2` `CMake` | Cross-platform CLI to inspect, edit, delete & extract album art from MP3 ID3 tags |
| [**inverted-search-engine-c**](https://github.com/antonyjose681/inverted-search-engine-c) | `C11` `Hash Table` `Linked List` | Modular inverted index search engine using a 27-bucket hash table & sorted nested linked lists |
| [**address-book-c**](https://github.com/antonyjose681/address-book-c) | `C11` `CSV` `CLI` | Dynamic-memory CLI contact manager with paginated table UI & atomic CSV persistence |

---

### Core Technical Stack

```text
Languages        : C (ISO C11 / Embedded C), Python, Kotlin, Verilog HDL, MicroPython, Shell, HTML/CSS/JS
Edge AI & Vision : PyTorch, TensorFlow / Keras, TFLite / TFLite Micro, ONNX, RKNN-Toolkit2, YOLOv8, OpenCV, CameraX
Federated & Sec  : Flower (flwr), NVIDIA FLARE, PyTorch Geometric (GCN), FedAvg/FedProx/FedSAG/FedProto, mTLS 1.3, Fernet AES-128
Edge Hardware    : Rockchip RK3588 (AXON 6-TOPS NPU), NVIDIA Jetson Orin Nano (CUDA), Quectel EVB-G5, RPi 5, STM32H743II, PIC18F/16F
Bus & IoT Radios : CAN Bus (250 kbps), I2C, SPI, UART, RTSP, UDP/IP (RFC 1350), Wi-Fi, BLE 5.2, Zigbee 3.0, LoRaWAN, Thread/Matter
VLSI & Tooling   : Xilinx Vivado, CMOS / Memristor / LECTOR, GCC, Make, CMake, MPLAB X / XC8, Linux, Git, GitHub Actions CI
```

---

<div align="center">

🌐 **Explore the interactive portfolio (22 curated projects):** [**https://antonyjose681.github.io**](https://antonyjose681.github.io)

</div>
