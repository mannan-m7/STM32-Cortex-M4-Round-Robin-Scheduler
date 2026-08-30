# STM32F407 Cortex-M4 Round-Robin Task Scheduler

## Overview

This project implements a simple round-robin task scheduler on the **STM32F407 Discovery board** using the ARM Cortex-M4 processor.

The project was developed as part of my hands-on learning of **Embedded Systems Programming on ARM Cortex-M3/M4 Processors**. The main purpose was to understand the fundamental mechanisms involved in task scheduling and context switching on a Cortex-M4.

## Hardware

- STM32F407 Discovery board
- On-board LEDs

## Software

- STM32CubeIDE
- Embedded C
- ARM Cortex-M4
- ARM GCC toolchain

## Scheduler Features

- Round-robin task scheduling
- Five task slots including an idle task
- Individual stack allocation for each task
- Task Control Block (TCB)
- SysTick-based scheduler timing
- PendSV-based context switching
- Process Stack Pointer (PSP)
- Main Stack Pointer (MSP)
- READY and BLOCKED task states
- Task delay/blocking mechanism
- LED-based task demonstration

## Task Configuration

The scheduler contains four application tasks and one idle task.

| Task | Function | LED |
|---|---|---|
| Task 0 | Idle task | — |
| Task 1 | LED task | Green |
| Task 2 | LED task | Orange |
| Task 3 | LED task | Blue |
| Task 4 | LED task | Red |

The SysTick timer is configured with a **1 kHz tick frequency**.

The application tasks use different delay periods to demonstrate task scheduling.

## Scheduler Architecture

```text
                 Application Tasks
                        │
                        ▼
                    SysTick
                        │
             ┌──────────┴──────────┐
             │                     │
       Update tick           Unblock tasks
             │                     │
             └──────────┬──────────┘
                        │
                        ▼
                    PendSV
                        │
              Save current context
                        │
                        ▼
                Select next task
                        │
                        ▼
               Restore task context
                        │
                        ▼
                  Next task runs
```

## Task Control Block

Each task has a Task Control Block containing:

- Process Stack Pointer value
- Block count
- Current task state
- Task handler function

Each task also has its own stack region in SRAM.

## Context Switching

The scheduler uses **PendSV** to perform context switching.

During a context switch:

1. The current task's PSP is obtained.
2. Registers R4-R11 are saved on the current task's stack.
3. The updated PSP is stored in the current task's TCB.
4. The scheduler selects the next READY task.
5. The next task's saved PSP is loaded.
6. Registers R4-R11 are restored.
7. The PSP is updated.
8. Execution continues with the selected task.

## SysTick and Task Delay

SysTick provides the scheduler's time base.

Each SysTick interrupt:

1. Increments the global tick count.
2. Checks blocked tasks.
3. Moves tasks whose delay has expired back to the READY state.
4. Requests a PendSV exception.

The task delay mechanism changes the current task to the BLOCKED state and stores the tick count at which the task should become ready again.

## LED Demonstration

The scheduler demonstrates multiple tasks by controlling the LEDs on the STM32F407 Discovery board at different rates.

This provides a simple physical demonstration of the scheduler switching between multiple tasks.

## Project Structure

```text
015_task_scheduler/
│
├── Inc/
│   ├── led.h
│   └── main.h
│
├── Src/
│   ├── led.c
│   ├── main.c
│   ├── syscalls.c
│   └── sysmem.c
│
├── Startup/
│   └── startup_stm32f407vgtx.s
│
├── STM32F407VGTX_FLASH.ld
├── STM32F407VGTX_RAM.ld
├── .cproject
├── .project
└── README.md
```

## Concepts Practiced

Through this project, I gained hands-on experience with:

- ARM Cortex-M4 architecture
- MSP and PSP
- Cortex-M exceptions
- SysTick
- PendSV
- Context switching
- Task stack initialization
- Task Control Blocks
- Round-robin scheduling
- Task blocking and unblocking
- Register-level programming
- STM32F407 microcontroller programming

## Course Reference

This project was developed while following the **Embedded Systems Programming on ARM Cortex-M3/M4 Processor** course on Udemy.

The project is maintained as a learning project to document my practical work with ARM Cortex-M4 scheduling, exception handling, and context switching.

## Learning Outcome

This project helped me understand how a basic task scheduler can be implemented at the Cortex-M4 level rather than relying on an existing RTOS.

The main areas practiced were task stack management, PSP/MSP operation, SysTick timing, PendSV-based context switching, and round-robin task selection.