The PACS is written in RUST using the kyber framework

It manages sqlite inventories and interoperates with the RIS vía rest methods.

It accesses DECK study resources written in sqlite using [Turso](https://github.com/tursodatabase/turso/tree/main/bindings/rust), a rust-embeded SQLite-compatible database library, which supports natively TOKIO async operations. 

Additionally, it implements "Prepared Statements", which are optimized query execution with parameter binding, very usefull for repetitive queries.
