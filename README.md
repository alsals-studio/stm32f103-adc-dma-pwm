# STM32F103RB 기반 20 kHz PWM 제어 및 1 kHz ADC-DMA 실시간 안전 모니터링 시스템

![Platform](https://img.shields.io/badge/MCU-STM32F103RBT6%20(72MHz)-blue)
![Framework](https://img.shields.io/badge/Framework-STM32CubeHAL%20%2F%20PlatformIO-orange)
![Simulation](https://img.shields.io/badge/Simulation-Proteus%208.17-green)
![Measurement](https://img.shields.io/badge/Measurement-Analog%20Discovery%202-red)

ARM Cortex-M3 기반 **NUCLEO-F103RB** 보드를 활용하여 **20 kHz 고주파 PWM 액추에이터 제어**, **TIM3 트리거 기반 1 kHz 다중 채널 ADC-DMA 샘플링**, **과부하·비상 정지(E-STOP) 안전 래치(Safety Latch)**, 그리고 **USART2(115200 bps) 실시간 상태 모니터링 및 복귀 제어**를 구현한 임베디드 시스템 프로젝트입니다.

* **시연 동영상 (YouTube):** [▶ 시뮬레이션 및 실보드(NUCLEO-F103RB + AD2) 구동 시연 영상 보기](https://www.youtube.com/shorts/KvCdsCbJN44)
* **대상 보드 및 계측기:** STMicroelectronics NUCLEO-F103RB, Digilent Analog Discovery 2, WaveForms

---

## 📌 주요 기능 (Key Features)

* **20.0 kHz 정밀 PWM 제어 (`TIM1_CH1`, `PA8`):** `72 MHz` 타이머 클럭에서 `PSC = 0`, `ARR = 3599` 설정을 통해 $50.0\text{ }\mu\text{s}$ 주기의 PWM 신호를 생성하며, `PA0` 입력 전압($0 \sim 3.30\text{ V}$)에 비례해 듀티비를 $0 \sim 100\%$ 범위로 선형 제어합니다.
* **1.00 kHz 등간격 ADC-DMA 샘플링 (`TIM3 TRGO` → `ADC1` → `DMA1`):** CPU 개입 없이 하드웨어 타이머 이벤트(`PSC = 719`, `ARR = 99`)로 매 $1.00\text{ ms}$마다 2개 아날로그 채널(`PA0`, `PA1`)을 12비트 분해능으로 변환·전송하며, 변환 완료 콜백에서 `PA7` 핀을 토글하여 샘플링 주기를 실시간 검증합니다.
* **하드웨어/소프트웨어 이중 안전 차단 (`E-STOP` Safety Latch):**
  * **과부하 보호:** `PA1` 감지 전압이 임계치($3.00\text{ V}$)를 초과할 경우 즉시 작동
  * **비상 정지 스위치:** `PB0` 입력이 `Low(GND)`로 떨어질 경우 즉시 작동
  * 차단 발생 시 즉시 PWM 듀티비를 `0%`($0\text{ V}$)로 강제하고 적색 경고 LED(`PA6`)를 점등하며, 위험 요소가 해소된 후에도 자동 재가동을 방지하는 **안전 래치** 상태를 유지합니다.
* **USART2 직렬 모니터링 및 원격 복귀 (`115200 bps`):** `200 ms` 주기로 현재 상태(`[NORMAL]` / `[E-STOP]`), 채널별 전압, PWM 듀티비를 출력하며, 과부하·비상 버튼이 해제된 상태에서 시리얼 터미널로 `'r'`(또는 `'R'`) 문자를 수신하면 정상 운전으로 복귀합니다.

---

## 🔌 하드웨어 핀 매핑 (Pinout & Wiring)

| MCU 핀 | Arduino 헤더 | 주변장치 기능 | 입출력 | 회로 및 계측기(Analog Discovery 2) 연결 |
| :--- | :--- | :--- | :--- | :--- |
| **`PA0`** | `A0` | `ADC1_IN0` (Rank 1) | Analog In | 듀티비 제어 지령 전압 ($0.00 \sim 3.30\text{ V}$, `RV1` 또는 AD2 `W1`) |
| **`PA1`** | `A1` | `ADC1_IN1` (Rank 2) | Analog In | 과부하 감시 센서 전압 (임계치 $3.00\text{ V}$, `RV2` 또는 AD2 `W2`) |
| **`PA8`** | `D7` | `TIM1_CH1` | PWM Out | $20\text{ kHz}$ 제어용 PWM 출력 (AD2 Scope `1+` 연결) |
| **`PA7`** | `D11` | `GPIO_Output` | Digital Out | $1\text{ kHz}$ ADC-DMA 샘플링 토글 출력 (AD2 Scope `2+` 연결) |
| **`PA5`** | `D13` | `GPIO_Output` | Digital Out | 정상 운전(`NORMAL`) 표시 녹색 LED (NUCLEO 온보드 `LD2`) |
| **`PA6`** | `D12` | `GPIO_Output` | Digital Out | 비상 정지(`E-STOP`) 경고 적색 LED ($330\text{ }\Omega$ 저항 직렬 연결) |
| **`PB0`** | `A3` | `GPIO_Input` (Pull-up) | Digital In | 하드웨어 비상 정지 버튼 (Active-Low, `GND` 접촉 시 차단) |
| **`PA2` / `PA3`** | `D1` / `D0` | `USART2_TX` / `RX` | UART | ST-LINK Virtual COM Port (`115200 bps`, `8-N-1`) |

---

## ⚙️ 주변장치 파라미터 및 타이밍 계산 근거

시스템 클럭(`SYSCLK`)은 ST-LINK MCO(`8 MHz`, `HSE_BYPASS`)를 PLL $\times 9$로 체배한 **`72 MHz`**를 기준으로 동작합니다.

| 주변장치 | 클럭 소스 | 레지스터 설정 | 계산식 및 동작 사양 |
| :--- | :--- | :--- | :--- |
| **TIM1 (PWM)** | `72 MHz` (APB2) | `PSC = 0`, `ARR = 3599` | $f_{\text{PWM}} = \frac{72\text{ MHz}}{(0+1)(3599+1)} = \mathbf{20.0\text{ kHz}}$ ($T = 50.0\text{ }\mu\text{s}$) |
| **TIM3 (Trigger)** | `72 MHz` (APB1 $\times 2$) | `PSC = 719`, `ARR = 99` | $f_{\text{ADC}} = \frac{72\text{ MHz}}{(719+1)(99+1)} = \mathbf{1.00\text{ kHz}}$ ($T = 1.00\text{ ms}$) |
| **ADC1 + DMA1** | `12 MHz` (PCLK2 / 6) | 12-bit, Scan, Circular | 2채널 연속 변환 (`adc_buf[2]`), $V_{\text{REF}} = 3.30\text{ V}$ |
| **USART2** | `36 MHz` (APB1) | `BaudRate = 115200` | $\text{USARTDIV} = \frac{36\text{ MHz}}{16 \times 115200} = 19.53125$ (`8-N-1`) |

---

## 📂 디렉터리 구조 (Directory Structure)

```text
├── firmware/                  # PlatformIO + STM32CubeHAL 펌웨어 프로젝트
│   ├── Core/
│   │   ├── Inc/               # main.h, stm32f1xx_hal_conf.h 등 헤더 파일
│   │   └── Src/
│   │       └── main.c         # 타이머·ADC-DMA·UART 제어 및 E-STOP 래치 로직
│   └── platformio.ini         # nucleo_f103rb 빌드 및 업로드 환경 설정
├── proteus/                   # Proteus 8.17 회로 시뮬레이션 프로젝트 (.pdsprj)
├── docs/                      # 실험 보고서 및 실측 파형 캡처 자료
└── README.md
```

---

## 🚀 빌드 및 실행 방법 (Build & Run)

### 1. 펌웨어 빌드 및 NUCLEO-F103RB 업로드
VS Code에서 PlatformIO 확장 프로그램을 설치한 뒤 `firmware/` 폴더를 열고 아래 명령어를 실행합니다.

```bash
# 펌웨어 빌드
pio run

# NUCLEO-F103RB 보드 업로드
pio run --target upload

# 시리얼 모니터 실행 (115200 bps)
pio device monitor -b 115200
```

### 2. 시리얼 모니터 출력 예시 및 복귀 명령
정상 운전 시 터미널에 `200 ms` 주기로 상태 로그가 출력되며, 과부하(`CH1 > 3.00 V`) 해소 후 소문자 `r`을 입력하면 정상 상태로 복귀합니다.

```text
[NORMAL] CH0: 1.65 V | CH1: 1.65 V | PWM Duty: 50.0%
[NORMAL] CH0: 0.66 V | CH1: 1.65 V | PWM Duty: 20.0%
[NORMAL] CH0: 2.64 V | CH1: 1.65 V | PWM Duty: 80.0%
[E-STOP] CH0: 2.64 V | CH1: 3.10 V | PWM Duty: 0.0%
[E-STOP] CH0: 1.65 V | CH1: 1.65 V | PWM Duty: 0.0%   # 전압 복구 후에도 안전 래치 유지
# 터미널에서 'r' 키 입력 시 복귀
[NORMAL] CH0: 1.65 V | CH1: 1.65 V | PWM Duty: 50.0%
```

---

## 📊 검증 결과 요약 (Simulation vs. Hardware Measurement)

Proteus 8.17 시뮬레이션(VSM 모델 내부 1/4 클럭 스케일링 반영)과 실제 NUCLEO-F103RB 보드 + Analog Discovery 2 실측을 통해 모든 설계 사양을 검증하였습니다.

| 검증 항목 | 설계 목표값 | Proteus 8.17 시뮬레이션 | NUCLEO-F103RB + AD2 실측 | 판정 |
| :--- | :--- | :--- | :--- | :---: |
| **PWM 주파수 (`PA8`)** | `20.00 kHz` (`50.0 µs`) | 약 `4.44 kHz` (1/4 클럭 스케일) | **`20.00 kHz`** (`50.0 µs`, 오차 0.0%) | ✅ |
| **기준 듀티비 (`1.65 V`)** | `50.0%` | `50.0%` (High:Low = 1:1) | **`50.0%`** (High `25.0 µs`, Low `25.0 µs`) | ✅ |
| **샘플링 주기 (`PA7`)** | `1.00 kHz` (`1.00 ms`) | 일정 주기 토글 확인 | **`1.00 kHz`** (반주기 `1.00 ms`) | ✅ |
| **듀티비 선형 가변** | `0.66 V` → `20%` / `2.64 V` → `80%` | `RV1` 조절 시 펄스 폭 비례 변화 | **`20.0%`** (`10.0 µs`) / **`80.0%`** (`40.0 µs`) | ✅ |
| **과부하 `E-STOP` 차단** | `CH1 > 3.00 V` 시 즉시 `0 V` | `PB0` 입력 시 스위칭 차단 & 적색 LED | `W2 = 3.10 V` 인가 시 **`0.00 V` 평탄 차단** | ✅ |
| **안전 래치 및 `'r'` 복귀** | 원인 해소 후 `'r'` 수신 시 복귀 | 파형 위주 검증 | `W2 = 1.65 V` 후 **`'r'` 입력 시 정상 복귀** | ✅ |