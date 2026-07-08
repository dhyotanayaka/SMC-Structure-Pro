# SMC Structure Pro

Version: 1.0 Draft

---

# 1. Project Overview

## 1.1 Purpose

SMC Structure Pro adalah indikator TradingView berbasis Pine Script v6 yang dirancang untuk mendeteksi struktur pasar menggunakan pendekatan Smart Money Concepts (SMC).

Seluruh engine dibangun secara modular agar dapat dikonversi ke Expert Advisor MQL5 tanpa mengubah algoritma inti.

---

## 1.2 Design Goals

Project harus memenuhi seluruh persyaratan berikut.

- Non-Repaint
- High Performance
- Modular Architecture
- Enterprise Coding Standard
- Object Pooling
- State Machine
- Ready for MQL5 Conversion
- Easy Maintenance
- Deterministic Logic

---

## 1.3 Supported Market

XAUUSD

---

## 1.4 Supported Timeframes

- M1
- M5
- M15
- M30
- H1
- H4

---

## 1.5 Unsupported Features

Engine tidak boleh menggunakan:

- ta.pivothigh()
- ta.pivotlow()
- ZigZag
- Repainting Algorithm

---

## 1.6 Core Philosophy

Project ini TIDAK menggunakan Pivot sebagai dasar Market Structure.

Market Structure adalah sumber utama.

Swing merupakan hasil dari Market Structure.

Bukan sebaliknya.

Hubungan engine:

Market Structure

↓

Swing Validation

↓

Trend

↓

IDM

↓

BOS

↓

CHOCH

Dengan demikian Swing tidak pernah ditentukan hanya karena bentuk candle.

Swing menjadi valid hanya jika memenuhi aturan Market Structure.

---

## 1.7 Project Layers

Project dibagi menjadi lima layer utama.

Layer 1

Foundation

Berisi:

- Constants
- Inputs
- Types
- Runtime
- Utilities

Layer 2

Infrastructure

Berisi:

- Object Pool
- Drawing Manager
- State Machine

Layer 3

Market Engine

Berisi:

- Swing
- Trend
- IDM

Layer 4

Structure Engine

Berisi:

- Internal BOS
- External BOS
- CHOCH

Layer 5

Presentation

Berisi:

- Line
- Label
- Alert
- Visualization

---

## 1.8 Engine Dependency

Foundation

↓

Infrastructure

↓

Market Engine

↓

Structure Engine

↓

Presentation

Dependency tidak boleh dibalik.

Presentation tidak boleh mempengaruhi Structure.

Structure tidak boleh mempengaruhi Market Engine.

Market Engine tidak boleh mempengaruhi Foundation.

---

## 1.9 Single Responsibility Principle

Setiap engine hanya memiliki satu tanggung jawab.

Swing Engine

Hanya mengelola Swing.

Trend Engine

Hanya mengelola Trend.

Drawing Manager

Hanya menggambar object.

Runtime

Hanya menyimpan state.

Utilities

Hanya menyediakan helper function.

---

## 1.10 Source of Truth

Seluruh keputusan trading harus berasal dari Rules.md.

Implementasi Pine Script tidak boleh menambahkan interpretasi baru.

Jika terjadi konflik antara kode dan Rules.md, maka Rules.md dianggap benar.