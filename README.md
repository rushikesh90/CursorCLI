# Terminal Intelligence for Cursor (Working Title)

An open-source VS Code / Cursor extension that brings **Warp-like terminal intelligence** to the integrated terminal — without replacing the terminal emulator, breaking enterprise rules, or consuming uncontrolled AI credits.

This project focuses on **command-aware AI assistance**, not terminal rendering.

---

## Why This Project Exists

Modern terminals generate valuable context (commands, errors, exit codes), but that context is largely unused by IDE AI assistants.

Warp demonstrates how powerful terminal-aware AI can be — however:
- Warp is a standalone terminal
- It cannot be embedded into VS Code / Cursor
- It is not easily extensible or enterprise-auditable

This project provides **80–90% of Warp’s intelligence value** directly inside Cursor / VS Code using:
- Native VS Code APIs
- Cursor’s built-in AI models
- Explicit, user-controlled AI invocation
- Local-only memory and caching

---

## Core Principles

- **OS-agnostic**: Works on Windows, macOS, and Linux
- **Shell-agnostic**: Supports bash, zsh, and PowerShell
- **Enterprise-safe**: No external APIs, no telemetry, no background AI calls
- **Cost-controlled**: AI is invoked only on explicit user actions
- **Non-invasive**: Does not modify shell configs or terminal behavior

---

## What This Is (and Is Not)

### ✅ This project provides:
- Command lifecycle awareness (command, exit code, cwd)
- AI-powered error explanation and fix suggestions
- Terminal-aware prompts using real execution context
- Local memory for repeated command intelligence
- Workflow-friendly command templates

### ❌ This project does NOT attempt to:
- Replace the VS Code terminal emulator
- Replicate Warp’s rendering or GPU acceleration
- Stream terminal output into an AI model
- Automatically invoke AI in the background
- Send data outside Cursor’s model boundary

---

## High-Level Architecture

# CursorCLI
