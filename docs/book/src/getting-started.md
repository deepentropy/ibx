# Getting Started

## Install

### Rust

```toml
[dependencies]
ibx = { git = "https://github.com/deepentropy/ibx" }
```

### Python

Each release attaches wheels for Linux x64, macOS arm64, macOS x64 and
Windows x64, one per CPython version from 3.11 to 3.14. No Rust toolchain is
needed to install one:

```bash
# The file for your platform and Python version, from the latest release
pip install ibx-<version>-cp313-cp313-<platform>.whl
```

From source, on any platform with a Rust toolchain:

```bash
pip install git+https://github.com/deepentropy/ibx
```

> Python wheels are built from the same Rust core via [PyO3](https://pyo3.rs) / [maturin](https://www.maturin.rs/).

### C++

```bash
git clone https://github.com/deepentropy/ibx
cmake -S ibx/cpp -B build/cpp -DCMAKE_BUILD_TYPE=Release
cmake --build build/cpp
```

> The C++ library has the classes of the official C++ client (`EClientSocket`, `EWrapper`, `EReader`, ...). It needs CMake, a C++14 compiler and a Rust toolchain. See the [C++ API](./api/cpp.md).

## Credentials

IBX connects directly to the broker's servers — there is no separate gateway process. Set your account credentials via environment variables:

```bash
export IB_USERNAME="your_username"
export IB_PASSWORD="your_password"
export IB_HOST="cdc1.ibllc.com"   # paper-trading host
```

> **Never** use a live account for testing. Use the paper account for unit and integration tests. The live account is only for read-only validation (login, contract details).

## Hello, world

### Rust

```rust
use ibx::api::client::{EClient, EClientConfig, Contract};
use ibx::api::wrapper::Wrapper;
use ibx::api::types::TickAttrib;

struct MyWrapper;
impl Wrapper for MyWrapper {
    fn tick_price(&mut self, req_id: i64, tick_type: i32, price: f64, _: &TickAttrib) {
        println!("tick_price req_id={req_id} type={tick_type} price={price}");
    }
}

fn main() {
    let mut client = EClient::connect(&EClientConfig {
        username: std::env::var("IB_USERNAME").unwrap(),
        password: std::env::var("IB_PASSWORD").unwrap(),
        host: "cdc1.ibllc.com".into(),
        paper: true,
        core_id: None,
        client_id: 0,
        copied_waits: false,
        code_provider: None,
        restart_token_file: None,
    }).unwrap();

    let spy = Contract { con_id: 756733, symbol: "SPY".into(), sec_type: "STK".into(), exchange: "SMART".into(), currency: "USD".into(), ..Default::default() };
    client.req_mkt_data(1, &spy, "", false, false);

    std::thread::sleep(std::time::Duration::from_secs(10));
}
```

### Python

```python
import os, threading
from ibx import EClient, EWrapper, Contract

class MyWrapper(EWrapper):
    def tick_price(self, req_id, tick_type, price, attrib):
        print(f"tick_price req_id={req_id} type={tick_type} price={price}")

w = MyWrapper()
c = EClient(w)
c.connect(
    username=os.environ["IB_USERNAME"],
    password=os.environ["IB_PASSWORD"],
    host="cdc1.ibllc.com",
    paper=True,
)
threading.Thread(target=c.run, daemon=True).start()

spy = Contract()
spy.con_id, spy.symbol, spy.sec_type = 756733, "SPY", "STK"
spy.exchange, spy.currency = "SMART", "USD"
c.req_mkt_data(1, spy, "", False)
```

## Next steps

- [Login (Rust)](./recipes/rust/login.md) · [Login (Python)](./recipes/python/login.md) — minimal connect / `next_valid_id` / disconnect
- [Streaming L2 Market Depth (Rust)](./recipes/rust/streaming-l2.md) — full L2 order book for two tickers
- [Order Lifecycle (Python)](./recipes/python/order-lifecycle.md) — place / modify / cancel / fill on a single order
