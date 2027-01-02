---
title: "PCO/OS — Python-first x86_64 operating system"
description: "An experimental UEFI-bootable x86_64 operating system exploring a Python-first kernel architecture with Codon and low-level C/Assembly components."
weight: 1
stack: "Codon · Python · C · NASM · LLVM · UEFI · QEMU · OVMF"
repo: "https://github.com/DiviyamPathak/pco_os"
tags: ["operating-systems","systems-programming","uefi"]
---

PCO/OS explores how a high-level language can participate in operating-system development while keeping hardware-facing code in C and Assembly.

The project brings together a custom UEFI boot path, memory management, interrupt handling, scheduling, user-space execution and a lightweight virtual file system.

The system includes:

- A custom EFI loader and BootInfo handoff to the kernel.
- Physical and virtual memory management, page tables and address-space handling.
- GDT, IDT, TSS, exception handling and Local APIC timer support.
- Preemptive multitasking, context switching and ring-3 user-space execution.
- A POSIX-inspired syscall layer, ELF64 loading and a virtual file system.
- An interactive serial shell for exercising kernel functionality.

[View the source repository](https://github.com/DiviyamPathak/pco_os).
