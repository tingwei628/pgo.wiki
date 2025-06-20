By ChatGPT

---

## **1. Golang 基礎數據結構與演算法**

> **考察點：Golang 內建資料結構、協程、Channel、鎖、演算法能力**

### **(1) LRU Cache**

**題目:**
請實作一個 **固定容量** 的 LRU Cache，提供 `Get(key)` 及 `Put(key, value)` 方法，若容量已滿則淘汰最久未使用的 Key。

```go
type LRUCache struct {
    // 你的實作
}

func Constructor(capacity int) LRUCache {
    // 你的實作
}

func (this *LRUCache) Get(key int) int {
    // 你的實作
}

func (this *LRUCache) Put(key int, value int) {
    // 你的實作
}
```

👉 **考察點：map + 雙向鏈表實作、並發安全（如果要求 thread-safe 可加鎖）**

---

### **(2) Advent of Code - String Parsing**

**題目:**
輸入一個字串，例如 `"(5+3)*2+1"`，請計算該數學表達式的值。

```go
func calculate(expression string) int {
    // 你的實作
}

func main() {
    fmt.Println(calculate("(5+3)*2+1")) // 輸出 17
}
```

👉 **考察點：遞歸下降解析 (Recursive Descent Parsing) 或 Shunting-yard 演算法**

---

## **2. Golang 體系常用開發框架**

> **考察點：gin、beego、echo 的基礎操作**

### **(3) Gin + WebSocket**

**題目:**
使用 Gin 實作一個 WebSocket 聊天伺服器，支援多用戶連線與訊息廣播。

```go
func main() {
    r := gin.Default()
    r.GET("/ws", handleWebSocket) // WebSocket 連線
    r.Run(":8080")
}
```

👉 **考察點：Gin + gorilla/websocket，並發處理**

---

### **(4) Beego ORM**

**題目:**
請使用 Beego ORM 撰寫一個 `User` 的 CRUD API，包含 `GET /user/:id`、`POST /user`、`PUT /user/:id`、`DELETE /user/:id`。

👉 **考察點：Beego 框架、ORM 操作**

---

## **3. Golang 內部機制**

> **考察點：GC、Go Runtime、協程調度**

### **(5) Go Runtime - 協程調度**

**題目:**
請撰寫一段程式，產生 100 萬個 goroutine，每個 goroutine 都會進行 `fmt.Println("Hello")`，但不能導致 OOM（記憶體不足）。

```go
func main() {
    // 你的實作
}
```

👉 **考察點：Golang M\:N 調度、GOMAXPROCS、Channel 控制併發數**

---

## **4. 雲端與 DevOps**

> **考察點：k8s、AWS/GCP、微服務架構**

### **(6) Kubernetes Health Check**

**題目:**
請使用 Golang 撰寫一個 HTTP Server，並設計 `/health` API，返回 `{"status": "ok"}`，此 API 會被 Kubernetes 探針 (`livenessProbe`) 用來監測健康狀態。

```go
func main() {
    // 你的實作
}
```

👉 **考察點：Gin + Kubernetes 健康檢查**

---

## **5. Golang 在遊戲領域的應用**

> **考察點：並發、即時通訊、狀態同步**

### **(7) 卡牌遊戲狀態同步**

**題目:**
使用 WebSocket 建立一個多人卡牌遊戲伺服器，玩家可以：

* `/join {player_id}` 加入房間
* `/play {player_id, card_id}` 出牌
* `/status` 查詢當前遊戲狀態

👉 **考察點：Goroutine + WebSocket + 狀態管理**

---

當然有！這裡是 **更進階的 Golang 練習**，涵蓋**高性能設計、分散式系統、微服務架構、遊戲同步**等，讓你能對應 **Senior Golang** 面試需求。

---

## **6. Golang 高性能並發**

> **考察點：Channel、Mutex、atomic、Worker Pool**

### **(8) 併發安全的計數器**

**題目:**
請實作一個 **高性能並發計數器**，支援 `Increment()` 和 `Value()` 方法，並確保線程安全。

```go
type Counter struct {
    // 你的實作
}

func (c *Counter) Increment() {
    // 你的實作
}

func (c *Counter) Value() int {
    // 你的實作
}
```

**加分點：**

* 使用 `sync.Mutex`
* 使用 `sync/atomic`
* 使用 `mapreduce` 模式最佳化

👉 **考察點：Golang 鎖與無鎖同步技術**

---

### **(9) Worker Pool**

**題目:**
請實作一個 Worker Pool，允許 10 個 goroutine **同時** 執行任務，並在所有任務完成後返回結果。

```go
func workerPool(tasks []func() int, workerCount int) []int {
    // 你的實作
}
```

**加分點：**

* 使用 **Channel 控制併發**
* 使用 **WaitGroup** 確保所有 worker 結束

👉 **考察點：Channel + WaitGroup 的應用**

---

## **7. 分散式與微服務**

> **考察點：RPC、gRPC、消息佇列、Kubernetes**

### **(10) gRPC - 訂單系統**

**題目:**
請使用 **gRPC** 建立一個簡單的「訂單系統」，支援：

1. `CreateOrder(userID, productID) -> orderID`
2. `GetOrder(orderID) -> Order`

👉 **考察點：protobuf、gRPC 服務設計、golang gRPC server**

---

### **(11) Kafka 訊息佇列**

**題目:**
請撰寫一個 Golang 程式，模擬 Kafka Producer / Consumer：

1. **Producer**：每秒發送 1000 條訊息
2. **Consumer**：消費這些訊息並計算處理速度

**加分點：**

* 使用 **sarama** Kafka client
* 設計 **異常恢復機制**

👉 **考察點：Kafka + Golang 並發最佳化**

---

## **8. 遊戲開發與即時同步**

> **考察點：WebSocket、狀態同步、Gossip Protocol**

### **(12) P2P Gossip Protocol**

**題目:**
請實作一個 **P2P Gossip 協議**，支援：

1. `Join(peerAddress)` 加入網路
2. `Broadcast(message)` 將訊息傳遞給所有節點
3. `Receive()` 接收來自其他節點的訊息

**加分點：**

* 使用 **WebRTC DataChannel** 來傳遞訊息
* 參考 **Scuttlebutt 協議** 設計

👉 **考察點：Gossip 消息傳遞、去中心化網路**

---

### **(13) 遊戲伺服器同步**

**題目:**
請設計一個 **遊戲伺服器**，確保 10 個玩家同時移動時，能在 **100ms 內同步位置**。

```go
type Player struct {
    ID     int
    X, Y   float64
}

func (p *Player) Move(dx, dy float64) {
    // 你的實作
}
```

**加分點：**

* 設計 **Delta Compression** 減少傳輸
* 使用 **時間戳排序** 解決網路延遲

👉 **考察點：遊戲同步、TCP/UDP、最佳化網路流量**

---

## **9. 雲端架構與 DevOps**

> **考察點：Kubernetes、監控、Auto-scaling**

### **(14) Prometheus 指標監控**

**題目:**
請實作一個 **HTTP Server**，支援：

1. `/metrics` API 提供 Prometheus 指標
2. 監控 API **請求數量、請求時間**

**加分點：**

* 使用 **prometheus-client-go**
* 設計 **Histogram + Summary 指標**

👉 **考察點：Prometheus 監控設計**

---

### **(15) K8s Auto-scaler**

**題目:**
請設計一個 **K8s Auto-scaler**，當 CPU 使用率高於 **80%** 時，自動 **scale out** 至 2 倍 Pod 數量。

**加分點：**

* 使用 **HPA (Horizontal Pod Autoscaler)**
* 設計 **K8s Custom Controller**

👉 **考察點：K8s 監控 + 自動擴展**

---

## **10. 進階 Golang 面試題**

> **考察點：高階語法、GC、Runtime**

### **(16) Golang GC 內部機制**

**題目:**
請回答：

1. Golang 為何採用 **三色標記 (Tri-color marking) GC**？
2. `GOGC=100` 代表什麼意思？
3. GC 如何影響高併發程式？

👉 **考察點：Golang 垃圾回收、記憶體管理**

---

### **(17) Golang 逃逸分析**

**題目:**
請解釋以下代碼，哪些變數會發生 **Heap 逃逸**，為什麼？

```go
func foo() *int {
    x := 10
    return &x
}

func bar() {
    y := make([]int, 1000)
    fmt.Println(y)
}
```

👉 **考察點：Heap vs Stack 分配、Golang 優化**

---

