---
title: Software
---

## Overview

This schematic is design to support IMU Sensor data sampling using a PIC1857Q43. It will utilize a 5V linear
regulator for Microcontroller power and a 3.3V Linear regulator for IMU and logic level shifter power. The
logic level shifter allows for communication between the PIC and the IMU though they operate
on different voltage levels. Finally, the IMU's values will be displayed as angular values
on a terminal via UART.

*Unable to Use BMI270 due to assembly issues, so differing states and communication between boards
done with button input.
## main.c
```c
#include <xc.h>
#include <stdint.h>

#include "mcc_generated_files/system/system.h"
#include "mcc_generated_files/uart/uart1.h"
#include "board/board.h"

#define BUTTON_MASK PIN7_MASK
#define DEBOUNCE_MS 20U

typedef enum {
  STOP,
  CWISE,
  CCWISE,
} turn_type_t;

turn_type_t readInputs(void) {
  if (((PORTF & PIN7_MASK) == 0) &&
      ((PORTF & PIN5_MASK) == 0) &&
      ((PORTE & PIN0_MASK) == 0)) {
    return STOP;
  }

  if (((PORTF & PIN7_MASK) != 0) &&
      ((PORTF & PIN5_MASK) == 0) &&
      ((PORTE & PIN0_MASK) == 0)) {
    return CWISE;
  }
  if (((PORTF & PIN7_MASK) == 0) &&
      ((PORTF & PIN5_MASK) != 0) &&
      ((PORTE & PIN0_MASK) == 0)) {
    return CCWISE;
  }
    return STOP;
}

void stopDirection(void) {
  LATA &= ~PIN4_MASK;
  LATA &= ~PIN3_MASK;
  LATE &= ~PIN2_MASK;
}

void CwiseDirection(void) {
  LATA |= PIN4_MASK;
  LATA &= ~PIN3_MASK;
  LATE &= ~PIN2_MASK;
}

void CCwiseDirection(void) {
  LATA &= ~PIN4_MASK;
  LATA |=  PIN3_MASK;
  LATE &= ~PIN2_MASK;
}

static void UART_Print(const char *str) {
    while (*str != '\0') {
        while (!UART1_IsTxReady()) {}

        UART1_Write((uint8_t)*str);
        str++;
    }
}

int main(void) {
    SYSTEM_Initialize();
    BOARD_Initialize();


    uint8_t count = 0;
    turn_type_t IMU_state = STOP;
    turn_type_t IR_State;

    while (1) {
      IR_State = readInputs();

      if ((PORTA & BUTTON_MASK) == 0) {
        __delay_ms(DEBOUNCE_MS);

        if ((PORTA & BUTTON_MASK) == 0) {
          IMU_state = (count++ % 3);
          LATE ^= PIN0_MASK;
        }
        while ((PORTA & BUTTON_MASK) == 0U){} // Wait for button to Be Released
      }

      if (IMU_state != IR_State) {
        IMU_state = STOP;
        UART_Print("DIFFERENT");
      }
        switch (IMU_state) {
          case STOP: {
            stopDirection();
            UART_Print("STOP\r\n");
            break;
          }
          case CWISE: {
            CwiseDirection();
            UART_Print("CWISE\r\n");
            break;
          }
          case CCWISE: {
            CCwiseDirection();
            UART_Print("CCWISE\r\n");
            break;
          }
        }
    }
}
````

![schematic](schematic.png)


## Resources

The schematic as a PDF download is available [here](schematic.pdf), and the Zip folder of the project [here](egr304_Board_Project.zip).
