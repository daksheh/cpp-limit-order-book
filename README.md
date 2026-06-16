# C++ Limit Order Book Matching Engine

A limit order book matching engine built in C++ implementing price-time priority 
matching with real market data replay and microsecond latency benchmarking.

> 🚧 Currently in development — commit history tracks the full build process

---

## Overview

This project simulates the core matching engine of a financial exchange. It ingests 
real historical tick data from Binance's public WebSocket API and processes orders 
through a price-time priority matching algorithm, measuring processing latency at 
p50/p95/p99 resolution — the performance metrics used in production HFT systems.

---

## What is an Order Book?

A financial exchange connects buyers and sellers through an order book — a real-time 
record of all outstanding buy and sell orders for a security. When a buy order's price 
meets a sell order's price, the exchange's matching engine executes a trade. Every 
exchange-listed security has one, processing millions of orders per day.

---

## Planned Features

- [x] Project architecture designed
- [ ] Order struct (id, price, quantity, side, timestamp)
- [ ] Limit order insertion
- [ ] Order cancellation
- [ ] Price-time priority matching engine
- [ ] L2 order book display
- [ ] Market order support
- [ ] Trade execution log
- [ ] Binance WebSocket API tick data ingestion and replay
- [ ] Latency benchmarking (p50, p95, p99 in microseconds)

---

## Matching Algorithm

This engine implements **price-time priority (FIFO matching)**:

1. **Price priority** — on the bid side, higher prices execute first; on the ask 
side, lower prices execute first
2. **Time priority** — at equal prices, the earliest arriving order executes first

> Order quantity does not affect matching priority

---

## Order Book Levels

| Level | Data Visible |
|-------|-------------|
| L1 | Best bid and best ask (top of book) |
| L2 | Aggregated price, quantity, and order count per level |
| L3 | Full visibility into every resting order at every price level |

---

## Data Structures

| Structure | Role |
|-----------|------|
| `std::map` | Maintains sorted price levels — bids in descending order, asks ascending |
| `std::queue` | Enforces time priority within each price level |
| `std::unordered_map` | O(1) order lookup and cancellation by order ID |
| `std::chrono` | Microsecond-resolution timestamp and latency measurement |

---

## Tech Stack

- **Language:** C++17
- **Compiler:** g++
- **Market Data:** Binance public WebSocket API
- **Performance Timing:** `std::chrono`
- **Version Control:** Git

---

## Build Instructions

> Coming soon as development progresses

---

## Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| 1 | Order struct + limit order insertion | 🔄 In progress |
| 2 | Matching engine + order cancellation | ⏳ Pending |
| 3 | L2 display + trade execution log | ⏳ Pending |
| 4 | Binance WebSocket API integration | ⏳ Pending |
| 5 | Latency benchmarking (p50/p95/p99) | ⏳ Pending |

---

## Author

**Dakshesh Prabhakar** — CS student at UMBC, targeting software engineering and 
quantitative trading roles  
[LinkedIn](https://www.linkedin.com/in/daksheshprabhakar/) | 
[GitHub](https://github.com/daksheh)
