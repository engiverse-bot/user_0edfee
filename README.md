# MiniKV – A Distributed Key-Value Store

MiniKV is a horizontally scalable **distributed key-value store** built in **Go**, designed as a learning + systems project inspired by production-grade databases like **Redis, DynamoDB, and etcd**.
It supports **sharding, replication, and fault tolerance**, with focus on simplicity, extensibility, and benchmarking.

---

## ✨ Features
- ⚡ **Horizontally Scalable** – consistent hashing for sharding across multiple nodes.
- 🔁 **Replication** – leader–replica model with async replication and persistent queues.
- 💾 **Durability** – write-ahead log (WAL) style persistence (via BoltDB).
- 🔄 **Cluster Management** – configuration via TOML files with validation safeguards.
- 📈 **Benchmarking Suite** – concurrent benchmarking tool for throughput and latency tests.
- 🛠️ **Operational Tooling** – APIs for resharding, adding/removing nodes, and maintenance endpoints.
- ✅ **Test Coverage** – unit tests for shard allocation, replication, and crash recovery.

---

## 🏗️ Architecture Overview
MiniKV consists of the following components:
1. **Shard Manager** – assigns keys to shards using FNV + consistent hashing.
2. **Replication Manager** – handles leader → replica replication, async persistence.
3. **Storage Layer** – BoltDB backend with append-only writes for durability.
4. **API Layer** – HTTP/REST interface for `GET`, `PUT`, `DELETE`.
5. **Config Layer** – TOML-based cluster topology with validation rules.

---

## 🚀 Getting Started

### Prerequisites
- Go 1.20+
- Docker (optional, for containerized deployment)

### Installation
```bash
# Clone the repo
git clone [https://github.com/adarshsahu460/MiniKV.git](https://github.com/adarshsahu460/MiniKV.git)
cd MiniKV

# Build
go build -o minikv ./cmd/minikv
```

### Running a Single Node

```bash
./minikv --config=configs/single-node.toml
```

### Running a Cluster

```bash
./minikv --config=configs/cluster.toml
```

---

## 📡 API Usage

### Put a Key

```bash
curl -X PUT http://localhost:8080/kv/user123 -d '{"value":"Adarsh"}'
```

### Get a Key

```bash
curl http://localhost:8080/kv/user123
```

### Delete a Key

```bash
curl -X DELETE http://localhost:8080/kv/user123
```

---

## 📊 Benchmarking

MiniKV comes with a built-in benchmarking suite.

```bash
go test -bench=. ./benchmarks
```

Sample Metrics:

* **Write Latency (p95):** ~3ms
* **Read Latency (p95):** ~1.5ms
* **Throughput:** 50k ops/sec on a 3-node cluster

---

## 🔍 Observability (Optional Enhancements)

* **Prometheus Metrics:** export latency, replication lag, cluster health.
* **Jaeger Tracing:** distributed tracing for PUT/GET requests.
* **Grafana Dashboards:** visualize throughput, latency, and failure rates.

---

## 📂 Project Structure

```
MiniKV/
│── cmd/            # CLI entrypoints
│── internal/       # core packages (sharding, replication, storage)
│── api/            # HTTP handlers
│── configs/        # TOML configs for single-node/cluster
│── benchmarks/     # benchmarking suite
│── tests/          # unit + integration tests
```

---

## 🛤️ Roadmap

* [ ] Add Raft consensus for stronger consistency
* [ ] gRPC interface (alongside REST)
* [ ] Real-time metrics with Prometheus + Grafana
* [ ] Support for transactions (multi-key ops)

---

## 🤝 Contributing

Contributions are welcome!
Open an issue or submit a PR if you’d like to improve MiniKV.

---

## 📜 License

MIT License. Free to use and modify.

---

## 👤 Author

**Adarsh Sahu**

* [GitHub](https://github.com/adarshsahu460)
* [LinkedIn](https://www.linkedin.com/in/adarsh-sahu-8888aa244/)
