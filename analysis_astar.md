# Phân Tích Dự Án: A* Matrix Pathfinding

## 1. Tổng Quan Dự Án

Dự án là một **demo trực quan thuật toán A\* (A-Star)** trên lưới 2D 20×20. Người dùng có thể:
- Click trái vào ô để di chuyển nhân vật (🚀) đến đó theo đường ngắn nhất.
- Click phải để vẽ/xoá chướng ngại vật.
- Chọn tìm đường theo 4 hướng hoặc 8 hướng (bao gồm đường chéo).
- Điều chỉnh tốc độ animation tìm đường.
- Reset lưới hoặc tạo chướng ngại ngẫu nhiên.

### Cấu Trúc File

| File | Vai trò |
|---|---|
| `index.html` | Cấu trúc giao diện: lưới, nút điều khiển, thanh tốc độ, radio chọn hướng |
| `style.css` | Giao diện: màu sắc từng loại ô (mở, đóng, đường đi, chướng ngại) và animation nhân vật |
| `script.js` | Toàn bộ logic: dựng lưới, sự kiện người dùng, thuật toán A\*, và animation |

---

## 2. Kiến Trúc & Luồng Hoạt Động

```mermaid
flowchart TD
    A[Khởi động trang] --> B[Tạo lưới 20×20]
    B --> C[Đặt nhân vật ngẫu nhiên]
    C --> D{Chờ sự kiện người dùng}

    D -->|Click trái vào ô| E[runTo: chạy A*]
    D -->|Click phải vào ô| F[Bật/tắt chướng ngại vật]
    D -->|Nút Xóa Lưới| G[clearGrid]
    D -->|Nút Ngẫu Nhiên| H[clearGrid + randomObstacles]

    E --> I[aStar: tìm đường]
    I -->|Tìm thấy| J[reconstruct: dựng đường đi]
    J --> K[animatePath: di chuyển nhân vật]
    K --> D
    I -->|Không tìm thấy| L[Alert: Không tìm thấy đường!]
    L --> D
```

---

## 3. Dữ Liệu Mỗi Ô (Node)

Mỗi ô trong lưới được biểu diễn bởi một object với các trường:

```js
{
  i, j,          // Hàng, cột (tọa độ)
  el,            // Phần tử DOM div tương ứng
  obstacle,      // true nếu là chướng ngại
  g,             // Chi phí thực từ điểm bắt đầu đến ô này
  h,             // Heuristic: ước lượng khoảng cách đến đích
  f,             // f = g + h (tổng chi phí ước tính)
  prev,          // Con trỏ về ô đến trước trong đường đi
  closed         // true nếu ô đã được xử lý xong
}
```

---

## 4. Màu Sắc Trực Quan Hóa

| Màu | Trạng thái |
|---|---|
| Xám nhạt `#f7f7f7` | Ô thông thường chưa xét |
| Xanh lá `#8f8` | Ô đang trong **Open Set** (hàng đợi chờ xét) |
| Xám đậm nhạt | Ô đã **Closed** (đã xét xong) |
| Vàng `#ff0` | Ô thuộc **đường đi tối ưu** cuối cùng |
| Tối `#333` | **Chướng ngại vật** |

---

## 5. Giải Thích Từng Hàm trong `script.js`

---

### `heuristic(a, b)` — Hàm Heuristic

```js
function heuristic(a, b) { return Math.hypot(a.i - b.i, a.j - b.j); }
```

**Mục đích:** Ước lượng khoảng cách từ ô `a` đến ô `b` (không qua chướng ngại).

**Cách hoạt động:**
- Dùng **khoảng cách Euclidean** (đường thẳng) — `Math.hypot(Δrow, Δcol)`.
- Heuristic này **admissible** (không bao giờ ước lượng quá cao so với chi phí thực), đảm bảo A\* luôn tìm được đường tối ưu.
- Phù hợp khi dùng cả 4 và 8 hướng vì đường chéo thực tế có cost = √2.

---

### `clearGrid(reposition = true)` — Xóa Lưới

```js
function clearGrid(reposition = true) {
  grid.flat().forEach(n => {
    n.obstacle = false;
    n.g = Infinity; n.h = 0; n.f = Infinity; n.prev = null; n.closed = false;
    n.el.className = 'cell';
  });
  if (reposition) placePlayerRandom();
  else updatePlayerPosition();
}
```

**Mục đích:** Reset toàn bộ lưới về trạng thái ban đầu.

**Cách hoạt động:**
- `grid.flat()`: chuyển mảng 2D thành mảng 1D để duyệt tiện hơn.
- Với mỗi ô: xoá chướng ngại, reset tất cả biến A\* về giá trị khởi tạo, xoá mọi class CSS trạng thái.
- Nếu `reposition = true` → đặt lại nhân vật ngẫu nhiên; nếu `false` → giữ nguyên vị trí nhân vật nhưng cập nhật lại vị trí hiển thị.

---

### `randomObstacles(prob = 0.25)` — Tạo Chướng Ngại Ngẫu Nhiên

```js
function randomObstacles(prob = 0.25) {
  grid.flat().forEach(n => {
    if (n === playerCell) return;
    if (Math.random() < prob) {
      n.obstacle = true;
      n.el.classList.add('obstacle');
    }
  });
}
```

**Mục đích:** Tạo chướng ngại vật ngẫu nhiên trên lưới.

**Cách hoạt động:**
- Duyệt qua tất cả ô.
- Bỏ qua ô mà nhân vật đang đứng (`playerCell`).
- Với mỗi ô, tung xúc xắc xác suất: nếu `random() < 0.25` (25%) thì đặt chướng ngại.

---

### `placePlayerRandom()` — Đặt Nhân Vật Ngẫu Nhiên

```js
function placePlayerRandom() {
  const cells = grid.flat().filter(n => !n.obstacle);
  playerCell = cells[Math.floor(Math.random() * cells.length)];
  updatePlayerPosition();
}
```

**Mục đích:** Đặt nhân vật vào một ô trống ngẫu nhiên.

**Cách hoạt động:**
- Lọc ra danh sách các ô không phải chướng ngại.
- Chọn ngẫu nhiên một ô trong danh sách đó bằng `Math.random()`.
- Gọi `updatePlayerPosition()` để cập nhật vị trí hiển thị CSS.

---

### `updatePlayerPosition()` — Cập Nhật Vị Trí Nhân Vật

```js
function updatePlayerPosition() {
  const gridRect = gridEl.getBoundingClientRect();
  const rect = playerCell.el.getBoundingClientRect();
  player.style.left = (rect.left - gridRect.left) + 'px';
  player.style.top  = (rect.top  - gridRect.top)  + 'px';
  player.style.display = 'flex';
}
```

**Mục đích:** Đặt element `#player` (con 🚀) đúng vị trí tuyệt đối trên ô hiện tại.

**Cách hoạt động:**
- `getBoundingClientRect()` lấy vị trí và kích thước phần tử so với viewport.
- Tính tọa độ tương đối của ô `playerCell` so với container `#grid` (dùng `position: relative`).
- Gán `left` và `top` để nhân vật chồng lên đúng ô.

---

### `runTo(dest)` — Chạy A* Đến Đích

```js
async function runTo(dest) {
  if (playerCell === dest) return;
  const mode = document.querySelector('input[name="dirs"]:checked').value;
  animating = true;
  const path = await aStar(playerCell, dest, mode);
  animating = false;
  if (path) {
    await animatePath(path);
    playerCell = dest;
  }
}
```

**Mục đích:** Điều phối toàn bộ quá trình: gọi A\*, rồi animate đường đi.

**Cách hoạt động:**
- Kiểm tra nếu đích là vị trí hiện tại thì bỏ qua.
- Đọc chế độ di chuyển (4 hoặc 8 hướng) từ radio button.
- Bật cờ `animating = true` để chặn các click khác trong lúc đang chạy.
- `await aStar(...)` → chạy thuật toán và trả về mảng path (hoặc null nếu không có đường).
- Nếu có đường, gọi `animatePath(path)` để di chuyển nhân vật, rồi cập nhật `playerCell`.

---

### `aStar(start, end, mode)` — Thuật Toán A*

```js
async function aStar(start, end, mode) {
  const dirs = mode === '8' ? DIRS8 : DIRS4;
  // Reset mọi node...
  const openSet = [];
  start.g = 0; start.h = heuristic(start, end); start.f = start.h;
  openSet.push(start);

  while (openSet.length) {
    openSet.sort((a,b) => a.f - b.f);
    const cur = openSet.shift();
    if (cur.closed) continue;
    cur.closed = true;
    if (cur === end) return reconstruct(cur);

    for (const {dx,dy,cost} of dirs) {
      // Xét từng ô láng giềng...
      const gNew = cur.g + cost;
      if (gNew < nb.g) {
        // Cập nhật và thêm vào open set
      }
    }
    await new Promise(r => setTimeout(r, speedControl.value)); // delay animation
  }
  alert('Không tìm thấy đường!');
  return null;
}
```

**Mục đích:** Triển khai thuật toán A\* có animation theo từng bước.

**Cách hoạt động theo từng bước:**

| Bước | Mô tả |
|---|---|
| **1. Khởi tạo** | Reset toàn bộ node. Đặt `g=0`, `h=heuristic`, `f=h` cho điểm bắt đầu. Đưa vào `openSet`. |
| **2. Vòng lặp chính** | Sắp xếp `openSet` theo `f` tăng dần. Lấy node có `f` nhỏ nhất (`shift()`). |
| **3. Kiểm tra đích** | Nếu node hiện tại là đích → gọi `reconstruct()` và trả về. |
| **4. Xét láng giềng** | Với mỗi hướng di chuyển hợp lệ: tính `gNew = cur.g + cost`. Nếu `gNew < nb.g` thì cập nhật đường đến `nb` (`prev = cur`) và thêm vào `openSet`. |
| **5. Animation** | `await setTimeout(...)` tạo độ trễ để người dùng nhìn thấy từng bước tìm đường. |
| **6. Không có đường** | Nếu `openSet` cạn mà không tìm thấy → alert thông báo. |

> [!NOTE]
> `openSet` được sắp xếp mỗi vòng lặp (O(n log n)) thay vì dùng Priority Queue (heap). Cách này đơn giản hơn nhưng kém hiệu quả hơn với lưới lớn. Với lưới 20×20 thì hoàn toàn đủ hiệu năng.

---

### `reconstruct(endNode)` — Dựng Lại Đường Đi

```js
function reconstruct(endNode) {
  const path = [];
  let cur = endNode;
  while (cur.prev) {
    if (cur !== playerCell && cur !== endNode) cur.el.classList.add('path');
    path.push(cur);
    cur = cur.prev;
  }
  return path.reverse();
}
```

**Mục đích:** Truy vết ngược từ đích về đầu để lấy đường đi tối ưu.

**Cách hoạt động:**
- Bắt đầu từ `endNode`, liên tục theo con trỏ `.prev` về trước.
- Tô màu vàng (`.path`) cho các ô trung gian (không cần tô đầu và cuối vì nhân vật đang ở đó).
- `path.reverse()` để mảng theo thứ tự từ đầu → cuối.
- Điều kiện dừng: `cur.prev === null` (đã về đến điểm xuất phát).

---

### `animatePath(path)` — Animation Di Chuyển Nhân Vật

```js
async function animatePath(path) {
  const gridRect = gridEl.getBoundingClientRect();
  updatePlayerPosition();
  for (const node of path) {
    const rect = node.el.getBoundingClientRect();
    player.style.left = (rect.left - gridRect.left) + 'px';
    player.style.top  = (rect.top  - gridRect.top)  + 'px';
    await new Promise(r => setTimeout(r, 100));
  }
}
```

**Mục đích:** Di chuyển nhân vật 🚀 từng bước theo đường đi đã tìm được.

**Cách hoạt động:**
- Duyệt từng `node` trong mảng `path` (từ đầu → đích).
- Cập nhật `left` và `top` của `#player` để nó "nhảy" sang ô tiếp theo.
- CSS `transition: left 0.1s linear, top 0.1s linear` làm cho chuyển động mượt mà.
- `await setTimeout(100ms)` giữ delay 100ms mỗi bước để dễ nhìn (không phụ thuộc vào `speedControl` — tốc độ animation di chuyển cố định).

---

## 6. Các Hằng Số và Biến Toàn Cục

| Tên | Loại | Mô tả |
|---|---|---|
| `rows`, `cols` | `const` | Kích thước lưới: 20×20 |
| `DIRS4` | `const[]` | 4 hướng di chuyển (trên/dưới/trái/phải), cost = 1 |
| `DIRS8` | `const[]` | 8 hướng (thêm 4 đường chéo), cost = √2 ≈ 1.414 |
| `playerCell` | `let` | Con trỏ đến ô hiện tại của nhân vật |
| `grid` | `let[][]` | Mảng 2D chứa tất cả node |
| `animating` | `let bool` | Cờ chặn click khi đang chạy thuật toán |
| `gridEl`, `player`, `speedControl` | DOM ref | Các phần tử HTML được dùng xuyên suốt |

---

## 7. Tóm Tắt Luồng Sự Kiện

```
Click trái vào ô
  └─► runTo(dest)
        ├─► aStar(start, dest, mode)  [async, có animation]
        │     ├─► heuristic(a, b)     [tính f cho mỗi node]
        │     └─► reconstruct(end)    [truy vết đường về]
        └─► animatePath(path)          [di chuyển nhân vật]
              └─► updatePlayerPosition() [cập nhật CSS]

Click phải vào ô
  └─► Toggle obstacle trực tiếp trên node

Nút "Xóa Lưới"
  └─► clearGrid(true) → placePlayerRandom() → updatePlayerPosition()

Nút "Ngẫu Nhiên"
  └─► clearGrid(true) → placePlayerRandom() → randomObstacles()
```
