# Hardware-C v3 MCU 引脚表（STM32H743VIT6，LQFP100）

固件建板级文件用。外设实例不变：SPI4（屏）、SDMMC1（SD 卡）、FDCAN1/2、USB OTG_HS 内置全速 PHY（PB14/PB15）、I2C1（触摸）、I2C4（扩展口）、USART1、UART7、SWD。

## 相对 v2.1（STM32H743ZIT6，LQFP144）换了端口位的信号

| 网络 | v2.1 引脚 | v3 引脚 | 备注 |
|---|---|---|---|
| USB_500MA_EN | PE3（2 脚） | **PD3**（84 脚） | GPIO |
| TYPEC_INT_N | PC13（7 脚） | **PA15**（77 脚） | 中断输入，EXTI15 |
| UART7_RX | PF6（18 脚） | **PE7**（37 脚） | UART7，AF7 |
| UART7_TX | PF7（19 脚） | **PE8**（38 脚） | UART7，AF7 |
| LCD_BL | PF8（20 脚） | **PA1**（23 脚） | PWM：TIM2_CH2 或 TIM5_CH2 |
| 5V_EN | PF9（21 脚） | **PD8**（55 脚） | GPIO |
| CAN1_STB | PC1（27 脚） | **PB11**（47 脚） | GPIO |
| USB_SUSPEND | PA0（34 脚） | **PA8**（67 脚） | GPIO |
| CAN2_STB | PA2（36 脚） | **PA5**（29 脚） | GPIO |
| CTP_RST | PD11（80 脚） | **PA2**（24 脚） | GPIO |
| WS_RST_N | PG2（87 脚） | **PC0**（15 脚） | GPIO |
| USB_VBUS_N | PG3（88 脚） | **PC6**（63 脚） | 中断输入，EXTI6 |
| LED_STAT | PA8（100 脚） | **PD14**（61 脚） | GPIO |
| 5V_PG | PA15（110 脚） | **PD10**（57 脚） | GPIO |
| SD_DET | PD4（118 脚） | **PD1**（82 脚） | 中断输入，EXTI1 |
| EXT_SOURCE_SELECTED | PD5（119 脚） | **PD9**（56 脚） | GPIO |
| SD_PWR_EN | PD7（123 脚） | **PC7**（64 脚） | GPIO |
| LCD_PWR_EN | PG9（124 脚） | **PA4**（28 脚） | GPIO |
| LCD_DC | PG13（128 脚） | **PA0**（22 脚） | GPIO |
| LCD_RST | PG14（129 脚） | **PC1**（16 脚） | GPIO |
| CTP_INT | PB4（134 脚） | **PA3**（25 脚） | 中断输入，EXTI3 |
| USB_HI_EN | PB5（135 脚） | **PD0**（81 脚） | GPIO |

删掉的信号：SDRAM 的全部 FMC 线和 SDRAM_PWR_EN，RGB 屏的 22 根 LTDC 线。

4 个中断输入用不同的 EXTI 线（15、3、1、6）。PA15、PB4 上电默认是 JTAG 上拉，只放输入信号；PC13 未使用。

## 全部 100 个引脚

| 脚号 | 引脚 | 网络 |
|---|---|---|
| 1 | PE2 | LCD_SCK |
| 2 | PE3 | — |
| 3 | PE4 | LCD_CS |
| 4 | PE5 | LCD_MISO |
| 5 | PE6 | LCD_MOSI |
| 6 | VBAT | VBAT_RTC |
| 7 | PC13 | — |
| 8 | PC14 | LSE_IN |
| 9 | PC15 | LSE_OUT |
| 10 | VSS | GND |
| 11 | VDD | +3V3 |
| 12 | PH0 | HSE_IN |
| 13 | PH1 | HSE_OUT |
| 14 | NRST | NRST |
| 15 | PC0 | WS_RST_N |
| 16 | PC1 | LCD_RST |
| 17 | PC2_C | WS_ADC |
| 18 | PC3_C | — |
| 19 | VSSA | GND |
| 20 | VREF+ | +3V3A |
| 21 | VDDA | +3V3A |
| 22 | PA0 | LCD_DC |
| 23 | PA1 | LCD_BL |
| 24 | PA2 | CTP_RST |
| 25 | PA3 | CTP_INT |
| 26 | VSS | GND |
| 27 | VDD | +3V3 |
| 28 | PA4 | LCD_PWR_EN |
| 29 | PA5 | CAN2_STB |
| 30 | PA6 | — |
| 31 | PA7 | — |
| 32 | PC4 | — |
| 33 | PC5 | — |
| 34 | PB0 | — |
| 35 | PB1 | — |
| 36 | PB2 | — |
| 37 | PE7 | UART7_RX |
| 38 | PE8 | UART7_TX |
| 39 | PE9 | — |
| 40 | PE10 | — |
| 41 | PE11 | — |
| 42 | PE12 | — |
| 43 | PE13 | — |
| 44 | PE14 | — |
| 45 | PE15 | — |
| 46 | PB10 | — |
| 47 | PB11 | CAN1_STB |
| 48 | VCAP | VCAP1 |
| 49 | VSS | GND |
| 50 | VDD | +3V3 |
| 51 | PB12 | CAN2_RX |
| 52 | PB13 | CAN2_TX |
| 53 | PB14 | USB_DM |
| 54 | PB15 | USB_DP |
| 55 | PD8 | 5V_EN |
| 56 | PD9 | EXT_SOURCE_SELECTED |
| 57 | PD10 | 5V_PG |
| 58 | PD11 | — |
| 59 | PD12 | EXP_SCL |
| 60 | PD13 | EXP_SDA |
| 61 | PD14 | LED_STAT |
| 62 | PD15 | — |
| 63 | PC6 | USB_VBUS_N |
| 64 | PC7 | SD_PWR_EN |
| 65 | PC8 | SD_D0 |
| 66 | PC9 | SD_D1 |
| 67 | PA8 | USB_SUSPEND |
| 68 | PA9 | USART1_TX |
| 69 | PA10 | USART1_RX |
| 70 | PA11 | CAN1_RX |
| 71 | PA12 | CAN1_TX |
| 72 | PA13 | SWDIO |
| 73 | VCAP | VCAP2 |
| 74 | VSS | GND |
| 75 | VDD | +3V3 |
| 76 | PA14 | SWCLK |
| 77 | PA15 | TYPEC_INT_N |
| 78 | PC10 | SD_D2 |
| 79 | PC11 | SD_D3 |
| 80 | PC12 | SD_CLK |
| 81 | PD0 | USB_HI_EN |
| 82 | PD1 | SD_DET |
| 83 | PD2 | SD_CMD |
| 84 | PD3 | USB_500MA_EN |
| 85 | PD4 | — |
| 86 | PD5 | — |
| 87 | PD6 | — |
| 88 | PD7 | — |
| 89 | PB3 | SWO |
| 90 | PB4 | — |
| 91 | PB5 | — |
| 92 | PB6 | I2C1_SCL |
| 93 | PB7 | I2C1_SDA |
| 94 | BOOT0 | BOOT0 |
| 95 | PB8 | — |
| 96 | PB9 | — |
| 97 | PE0 | — |
| 98 | PE1 | — |
| 99 | VSS | GND |
| 100 | VDD | +3V3 |
