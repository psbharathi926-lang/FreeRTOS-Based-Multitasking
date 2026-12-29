RTOS AND TASK EXPLANATION

1. Introduction

RTOS stands for Real-Time Operating System. It is an operating system designed to manage multiple tasks and execute them within a specified time. It is widely used in embedded systems.

2. What is a Task?

A task is an independent unit of work performed by the processor. Each task performs a specific operation and has its own execution time and priority.

3. Working of FreeRTOS in Our Project

In our STM32 FreeRTOS multitasking project, three tasks are created:

1. Task 1 – LED Task: Toggles LED 1 every 500 milliseconds.
2. Task 2 – Status LED Task: Toggles LED 2 every 1 second.
3. Task 3 – Monitor Task: Prints a status message on the Serial Monitor every 2 seconds.

The FreeRTOS scheduler manages these tasks and allows them to operate independently.

4. Advantages of RTOS

1. Supports multitasking.
2. Provides task scheduling.
3. Improves system efficiency.
4. Supports task priorities.
5. Provides predictable task execution.

5. Conclusion

This project demonstrates the working of FreeRTOS using an STM32 microcontroller. It explains how multiple tasks execute independently using different time delays. It helps us understand task creation, scheduling and multitasking in embedded systems.
