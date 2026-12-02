# STM32F103RB 기반 듀얼 채널 DMA 센서 스캔 및 20 kHz PWM 부하 제어 시스템

TIM3(1 kHz) 하드웨어 트리거와 DMA Circular 모드로 2채널 아날로그 입력을 실시간 수집하여 20 kHz PWM 듀티를 제어하고, EXTI 비상 차단 및 USART2 원격 모니터링을 수행하는 임베디드 제어 시스템입니다.

## 1. 시스템 스펙 (주변장치 및 핵심 설정값)

| 구분 | 주변장치 | 핵심 설정값 | 역할 |
| :--- | :--- | :--- | :--- |
| **시스템 클럭** | RCC | HSE Bypass 8 MHz → PLL ×9 = **72 MHz** (APB1: 36 MHz, APB2: 72 MHz) | 전체 시스템 기준 클럭 |
| **필수 1 (ADC)** | ADC1 (IN0, IN1) | 12-bit, Scan Mode, **채널당 1 kHz** (TIM3 TRGO 트리거, ADCCLK 12 MHz) | 목표 듀티(PA0) 및 과부하 피드백(PA1) 측정 |
| **필수 2 (PWM)** | TIM1_CH1 (PA8) | **20 kHz** (`PSC = 0`, `ARR = 3599`, 분해능 ≈ 11.8 bit) | 부하 구동용 PWM 신호 출력 |
| **필수 3 (UART)** | USART2 (PA2/PA3) | **115200 bps, 8N1** (`BRR = 0x139`), 200 ms 주기 송신 및 RX 인터럽트 | 실시간 상태 모니터링 및 원격 명령 수신 |
| **후보 1 (DMA)** | DMA1 Channel 1 | Circular Mode, Half-Word (`uint16_t adc_buf[2]`), 전송 완료 인터럽트 | CPU 개입 없는 2채널 ADC 데이터 자동 전송 |
| **후보 2 (GPIO)** | PA5, PA6, PA7, PB0 | Output (PA5 정상 LED, PA6 경고 LED, PA7 1 kHz 검증 핀), EXTI0 (PB0 버튼) | 상태 표시, 샘플링 주기 실측, 비상 정지 입력 |

## 2. 동작 요약

1. **데이터 수집 (TIM3 → ADC1 → DMA):** TIM3가 1 kHz(1 ms) 주기로 업데이트 이벤트를 발생시키면 ADC1이 `PA0`(목표치)와 `PA1`(피드백)을 연속 변환하고, DMA1이 결과를 `adc_buf[2]`에 저장한 뒤 완료 콜백을 호출합니다.
2. **제어 및 안전 차단 (DMA Callback → TIM1 / GPIO):**
   * **정상 모드 (`NORMAL`):** `PA0` 전압(0~3.3 V)에 비례해 `PA8`의 20 kHz PWM 듀티(0~100%)를 갱신하고 정상 LED(`PA5`)를 점등합니다.
   * **비상 차단 (`E-STOP`):** `PA1` 피드백 전압이 3.0 V를 초과하거나 비상 버튼(`PB0`)을 누르면 즉시 PWM 듀티를 0%로 차단하고 경고 LED(`PA6`)를 점등합니다.
3. **모니터링 및 원격 제어 (USART2):** 200 ms마다 현재 모드, CH0/CH1 전압, PWM 듀티를 시리얼 터미널로 전송하며, `'m'`(모드 전환) 또는 `'r'`(비상 차단 해제) 문자 수신 시 즉시 상태를 변경합니다.

## 3. 저장소 구조

```text
stm32f103-adc-dma-pwm/
├── firmware/       # STM32CubeMX(.ioc), PlatformIO 설정 및 HAL 소스코드
├── proteus/        # Proteus 시뮬레이션 프로젝트(.pdsprj)
├── schematic/      # 하드웨어 결선 및 회로도
├── docs/           # 계산 시트, Proteus 및 Analog Discovery 2 측정 캡처
└── README.md

