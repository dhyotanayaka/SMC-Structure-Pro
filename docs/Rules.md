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

---

# 2. Architecture

## 2.1 Overview

SMC Structure Pro dibangun menggunakan arsitektur modular.

Setiap engine memiliki satu tanggung jawab (Single Responsibility Principle) dan hanya dapat berinteraksi melalui Runtime serta struktur data yang telah ditentukan.

Tidak ada engine yang boleh mengakses atau mengubah data internal engine lain secara langsung.

---

## 2.2 Architecture Layers

Layer 1 — Foundation

Berisi:

- Constants
- Inputs
- Enums
- Types
- Utilities

Layer ini tidak memiliki dependency terhadap engine lain.

---

Layer 2 — Core Infrastructure

Berisi:

- Runtime
- Object Pool
- Drawing Manager
- State Machine

Layer ini menyediakan layanan untuk seluruh engine.

---

Layer 3 — Market Engine

Berisi:

- Swing Candidate
- Swing Detection
- Swing Validation
- Swing Confirmation
- Trend Engine

Layer ini hanya bertanggung jawab membentuk struktur dasar market.

---

Layer 4 — Structure Engine

Berisi:

- IDM Engine
- Internal BOS
- External BOS
- CHOCH

Layer ini menggunakan hasil dari Market Engine.

Layer ini tidak boleh membuat Swing baru.

---

Layer 5 — Presentation

Berisi:

- Drawing
- Labels
- Alerts

Presentation hanya membaca data.

Presentation tidak boleh mengubah Runtime.

Presentation tidak boleh mengubah Market Structure.

---

## 2.3 Dependency Rule

Dependency hanya boleh mengalir ke bawah.

Foundation

↓

Infrastructure

↓

Market Engine

↓

Structure Engine

↓

Presentation

Dependency terbalik tidak diperbolehkan.

---

## 2.4 Runtime Ownership

Seluruh state global disimpan pada Runtime.

Engine tidak boleh menyimpan state global sendiri.

Runtime menjadi satu-satunya Source of Truth selama indikator berjalan.

---

## 2.5 Engine Communication

Komunikasi antar engine dilakukan melalui:

- RuntimeContext
- SwingPoint
- StructurePoint
- DrawObject

Engine tidak boleh memanggil engine lain untuk mengubah state secara langsung.

---

## 2.6 Drawing Policy

Engine market structure tidak boleh memanggil:

- line.new()
- label.new()
- line.delete()
- label.delete()

Semua visualisasi dilakukan melalui Drawing Manager.

---

## 2.7 Object Lifetime

TradingView object harus dikelola menggunakan Object Pool.

Engine tidak boleh membuat object visual tanpa melalui Object Pool.

---

## 2.8 Error Handling

Apabila suatu engine gagal menghasilkan data valid:

- Runtime tetap dipertahankan.
- Engine lain tidak boleh crash.
- Engine cukup mengembalikan state "tidak valid".

Tidak boleh melakukan reset global tanpa aturan yang jelas.

---

## 2.9 Future Compatibility

Seluruh arsitektur harus dapat dipindahkan ke MQL5 tanpa mengubah algoritma inti.

Perubahan hanya diperbolehkan pada lapisan Presentation dan API Trading Platform.