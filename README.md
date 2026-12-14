# Limit Order Book & Matching Engine

[![CI](https://github.com/ad-kat/Limit-order-book-and-Matching-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/ad-kat/Limit-order-book-and-Matching-engine/actions/workflows/ci.yml)

A C++20 price-time priority matching engine capable of ~1.9M operations/sec with sub-microsecond median latency. The C++ engine is the actual project - FastAPI, React dashboard, LLM commentary agent, and synthetic market data feed are demonstration infrastructure layered on top.

**Live demo:** [lob-matching-engine.vercel.app](https://lob-matching-engine.vercel.app) · **API:** [ad-kat-lob-engine.hf.space](https://ad-kat-lob-engine.hf.space)

---

![Dashboard demo](assets/demo.gif)

| Metric | Value |
|--------|-------|
| Throughput | ~1.9M ops/sec |
| Latency p50 | 0.4 µs |
| Latency p95 | 0.9 µs |
| Workload mix | 70% limit / 20% cancel / 10% market |
| Operations | 1,000,000 |
| RNG seed | 42 (deterministic) |

> Benchmark environment: GCC 13.3, CMake 3.28, C++20, flags: `-O3 -DNDEBUG`. Run `./build/lob --bench 1000000` to reproduce. CPU model not pinned - rerun on target hardware for authoritative numbers.

---

## System Architecture

![System architecture](assets/architecture.png)

**Input layer:** Synthetic order flow is derived from real Yahoo Finance 1-minute OHLCV bars fetched via `yfinance`. Bar low/high map to synthetic bid/ask prices; relative volume maps to order quantity; volume spikes trigger synthetic market orders. This is not an ITCH or Level-2 feed.

**Core:** A C++20 `OrderBook` runs as a long-lived subprocess. The FastAPI server communicates with it over stdin/stdout using a line-delimited text protocol. An `asyncio.Lock` serializes concurrent HTTP requests so commands never interleave.

**Output:** Every trade and book update is broadcast over WebSocket `/ws` to all connected clients. An LLM commentary agent fires every 8 seconds with a one-sentence market narration, subject to a fingerprint-based 60-second cache.

---

## Why these data structures

The cancel path is where most LOB implementations get it wrong. A naïve approach scans the price-level queue linearly - O(n) per cancel, which falls apart under real order churn.

Here, each resting order is indexed in `unordered_map<OrderId, list::iterator>`. Cancellation is O(1): look up the iterator, call `list::erase()`, done. `std::list` is the right structure because erase-by-iterator is O(1) and does not invalidate other iterators - something `std::deque` cannot offer.

Price levels live in `std::map<int64_t, Level>` (bids with `std::greater<>` for descending order), keeping the best bid/ask at `begin()` without manual sorting. Insertion and removal of price levels are O(log P) where P is the number of active price levels - a deliberate trade-off that keeps the design inspectable.

A `std::shared_mutex` allows concurrent read-only best-bid/best-ask queries; matching, insertion, and cancellation hold an exclusive lock. The engine is thread-safe at the data-structure level but is not a parallel matching engine.

---

## Benchmark

```bash
# Clean Release build
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target lob -j$(nproc)

# Single run
./build/lob --bench 1000000

# Ten pinned runs (Linux) for stable numbers
for i in {1..10}; do
  taskset -c 0 ./build/lob --bench 1000000
done | tee benchmark_runs.txt
```

**Workload:** 70% limit adds · 20% cancellation attempts · 10% market orders. Limit prices 95–105, quantities 1–10. Latency sampled every 1,000th operation (~1,000 samples per run). The benchmark reports `cancel_ok` and `cancel_miss` separately because cancellations targeting orders that have already filled are counted as attempts, not hits.

The benchmark does not currently calculate p99 or p99.9 - those should not be quoted until the harness is extended and rerun with a larger sample population.

---

## LLM Commentary Agent

Every 8 seconds a snapshot of engine state (symbol, best bid/ask, spread, recent trades, last event type) is sent to an LLM provider. The response is broadcast as a `commentary` WebSocket event.

**Provider chain (source of truth: `api/commentary.py`):**

```
Groq / gpt-oss-20b  →  Gemini 2.0 Flash  →  static fallback string
```

Groq is attempted first when `GROQ_API_KEY` is set. After three consecutive Groq failures the provider is bypassed for 120 seconds and Gemini is tried. The dashboard badge reflects which provider actually responded (`groq · gpt-oss-20b`, `gemini-flash`, or `cached`).

**Cache:** Responses are keyed by a fingerprint of `symbol + price_bucket ($0.50) + spread_bucket ($0.10) + last_event + trade_bucket`. TTL is 60 seconds. The LLM does not participate in matching decisions and cannot modify the order book.

---

## Market Data

The system uses **real Yahoo Finance OHLCV data as an input signal**, but the individual orders fed into the matching engine are **synthetically generated** from those bars:

- Bar low → synthetic bid price
- Bar high → synthetic ask price
- Relative volume → synthetic order quantity
- ~20% of generated orders → random cancellations
- Volume > 1.5× average → synthetic market order
- Close above/below open → direction of that market order

A precise description: *replays synthetic order flow derived from real Yahoo Finance 1-minute OHLCV bars through the C++ matching engine.* The system does not ingest a NASDAQ ITCH stream, Level-2 feed, or native exchange order-by-order data.

---

## Personal Contributions and Design Decisions

I designed and implemented the matching-engine core and the full surrounding demonstration stack.

**C++ engine:** `OrderBook` price-level and FIFO queue design; O(1) cancellation index (`unordered_map<OrderId, list::iterator>`); trade generation and partial/multi-level fill handling; interactive stdin/stdout command protocol; file-replay mode; mixed-workload benchmark harness.

**FastAPI layer:** async subprocess bridge; `asyncio.Lock` command serialization; REST endpoints and WebSocket broadcasting.

**Market data and LLM:** Yahoo Finance OHLCV-to-order-flow conversion rules; cancellation and volume-spike simulation; LLM prompt construction, Gemini/Groq fallback orchestration, and fingerprint-based response cache.

**Frontend and deployment:** React/Vite visualization and WebSocket client; mock-data fallback for offline mode; multi-stage Docker build; HuggingFace Spaces and Vercel deployment.

**Tests:** six GoogleTest cases covering basic matching, FIFO same-price priority, market orders, multi-level fills, cancellation, and cancel-of-already-filled-order.

**What is not novel:** Price-time priority (FIFO) is a standard exchange matching policy. Using an ordered structure for price levels and queues for orders at a price level is a conventional LOB design. The project applies established ideas in its own implementation, using standard C++ library facilities (`std::map`, `std::list`, `std::unordered_map`, `std::shared_mutex`, `std::atomic`) and third-party libraries for infrastructure (GoogleTest, FastAPI, Pydantic, yfinance, React, Vite, Groq, Gemini).

**Known limitations:** No FIX ingestion, persistence, amend/replace, IOC/FOK, iceberg orders, stop orders, auction phases, or exchange-grade risk controls. Market orders that exceed available liquidity are discarded rather than partially filled as a resting order. The API exposes best bid/ask and trades but not the full native depth, so the React visualization is a demonstration of order-book activity, not a lossless Level-2 reconstruction. All writes are serialized - this is not a lock-free or horizontally parallel matching engine.

---

## Running Locally

Three terminals. Run them in order.

### Terminal 1 - C++ engine + API

```bash
python3 -m venv lobenv
pip install -r requirements.txt
source lobenv/bin/activate

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target lob -j$(nproc)

LOB_BINARY=./build/lob uvicorn api.main:app --reload --port 8000
```

Swagger UI: http://localhost:8000/docs

### Terminal 2 - React dashboard

```bash
cd lob-dashboard
export PATH=/usr/bin:$PATH   # WSL only: fixes Windows Node conflict
npm install
npm run dev
# → http://localhost:5173
```

### Terminal 3 - Market data feed (optional, runs automatically on HF Spaces)

```bash
source lobenv/bin/activate
python3 market_feed.py --ticker AAPL --speed 0.2
```

### Environment variables

Create `.env` in the project root (gitignored):

```
GROQ_API_KEY=your_groq_key        # primary provider - free at console.groq.com, no card required
GEMINI_API_KEY=your_gemini_key    # fallback; optional
```

---

## REST API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Engine status |
| `GET` | `/book` | Best bid / best ask / spread |
| `POST` | `/orders/limit` | Place a limit order |
| `POST` | `/orders/market` | Place a market order |
| `DELETE` | `/orders/{id}` | Cancel a resting order |

Place a sell then cross the spread:

```bash
curl -X POST http://localhost:8000/orders/limit \
  -H "Content-Type: application/json" \
  -d '{"order_id": 1, "side": "SELL", "price": 101, "qty": 10}'

curl -X POST http://localhost:8000/orders/limit \
  -H "Content-Type: application/json" \
  -d '{"order_id": 2, "side": "BUY", "price": 103, "qty": 5}'
# → "trades": [{"price": 101, "qty": 5, "buy_id": 2, "sell_id": 1}]
```

WebSocket events:

| Event | Payload |
|-------|---------|
| `trade` | `{price, qty, buy_id, sell_id}` |
| `book` | `{best_bid, best_ask, spread}` |
| `cancel` | `{order_id, book}` |
| `commentary` | `{symbol, text, event}` |

Watch live:

```bash
npm install -g wscat && wscat -c ws://localhost:8000/ws
```

---

## Tests

```bash
cmake --build build --target lob_tests -j$(nproc)
ctest --test-dir build --output-on-failure
```

Six cases: basic matching · FIFO same-price priority · market orders · multi-level fills · cancel · cancel of already-filled order.

---

## Docker

```bash
docker compose up --build
```

Multi-stage: Stage 1 compiles on Ubuntu 24.04, Stage 2 copies the binary into `python:3.12-slim`. Port `7860` for HuggingFace Spaces compatibility.

---

## Project Structure

```
.
├── src/
│   ├── main.cpp            # Interactive / file-replay / benchmark modes
│   └── order_book.cpp      # Matching engine
├── include/
│   └── order_book.hpp      # OrderBook, Order, Trade, Side
├── api/
│   ├── main.py             # FastAPI app + market feed background task
│   ├── engine.py           # Async subprocess bridge
│   ├── models.py           # Pydantic models
│   ├── ws_manager.py       # WebSocket broadcast manager
│   └── commentary.py       # LLM commentary (Gemini → Groq → static)
├── lob-dashboard/          # React + Vite dashboard
│   └── src/
│       ├── App.jsx
│       ├── hooks/useLOB.js
│       └── components/
│           ├── OrderBook.jsx
│           ├── TradeTape.jsx
│           ├── StatsBar.jsx
│           └── Commentary.jsx
├── tests/                  # GoogleTest suite
├── data/sample.txt         # Hand-written order feed for replay mode
├── assets/
│   ├── architecture.png    # System architecture diagram
│   └── dashboard.webp      # Dashboard screenshot
├── market_feed.py          # Standalone market data script (local use)
├── Dockerfile              # Multi-stage: Ubuntu C++ → python:3.12-slim
├── docker-compose.yml
└── requirements.txt
```

---

## Roadmap

- [x] C++ matching engine - price-time priority FIFO, ~1.9M ops/sec, sub-µs latency
- [x] O(1) cancel - `unordered_map<OrderId, list::iterator>` index
- [x] Thread-safe LOB - `std::shared_mutex` for concurrent read access
- [x] Benchmark harness - mixed workload, p50/p95 latency reporting
- [x] GoogleTest suite - matching, FIFO priority, market orders, multi-level fills, cancel
- [x] FastAPI layer - REST + WebSocket, async subprocess bridge
- [x] Synthetic order flow from Yahoo Finance 1-minute OHLCV bars
- [x] Docker - multi-stage build, HuggingFace Spaces compatible
- [x] React dashboard - live order book depth + trade tape + LLM commentary
- [x] LLM commentary - Gemini 2.0 Flash primary, Groq/Llama-3.3-70B fallback, fingerprint cache
- [x] Deploy - HuggingFace Spaces (API) + Vercel (dashboard)
- [x] GitHub Actions CI - build + test on every push
- [ ] p99/p99.9 latency sampling - requires larger sample population
- [ ] Fix Commentary.jsx provider badge - should reflect actual provider used
- [ ] SQLite trade log - persist sessions across restarts
- [ ] FIX 4.2 parser - industry-standard order ingestion

---

**Adri Katyayan** - [LinkedIn](https://www.linkedin.com/in/adri-katyayan-21a0b2222/) · [GitHub](https://github.com/ad-kat)  
MS Computer Science, Stony Brook University
