# Bug Report — Order Management System

---

## Issue 1 — SQL Injection in Customer Search

**What:** The `/api/customers/search` endpoint builds a SQL query using string concatenation with raw user input instead of a parameterized query.

**Where:** `backend/routes/customers.js` — `GET /search` handler

```js
const query = "SELECT * FROM customers WHERE name ILIKE '%" + name + "%'";
const result = await pool.query(query);
```

**Why it matters:** An attacker can pass a malicious `name` parameter to manipulate the query, dump the entire database, or destroy data. This is OWASP Top 10 and the most critical vulnerability in this codebase.

**How to fix:**
```js
const result = await pool.query(
  'SELECT * FROM customers WHERE name ILIKE $1',
  [`%${name}%`]
);
```

---

## Issue 2 — Hardcoded Database Credentials

**What:** Database credentials are hardcoded in source code and `docker-compose.yml`, committed to Git in plaintext.

**Where:**
- `backend/config/db.js` — Pool configuration
- `docker-compose.yml` — `db` service environment block

```js
const pool = new Pool({
  user: 'admin',
  password: 'admin123',
  host: 'db',
  database: 'orderdb',
});
```

**Why it matters:** Anyone with repo access can see the database password and connect directly, bypassing the API entirely.

**How to fix:** Use environment variables via a `.env` file (added to `.gitignore`):

```js
const pool = new Pool({
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
});
```

```yaml
# docker-compose.yml
backend:
  environment:
    DB_USER: ${DB_USER}
    DB_PASSWORD: ${DB_PASSWORD}
    DB_HOST: db
    DB_NAME: orderdb
```

---

## Issue 3 — N+1 Query Problem in GET /orders

**What:** The `GET /api/orders` endpoint fetches all orders then fires 2 extra database queries per order inside a loop to get customer and product details.

**Where:** `backend/routes/orders.js` — `GET /` handler

```js
for (const order of orders) {
  const customerResult = await pool.query('SELECT name, email FROM customers WHERE id = $1', [order.customer_id]);
  const productResult  = await pool.query('SELECT name, price FROM products WHERE id = $1', [order.product_id]);
}
```

**Why it matters:** With 100 orders this fires 201 queries per request. The orders page will become extremely slow as data grows. Ironically the single-order endpoint `GET /:id` already uses a correct JOIN — this endpoint just doesn't.

**How to fix:** Use a single JOIN query:

```js
const result = await pool.query(`
  SELECT o.*,
         c.name  AS customer_name,  c.email AS customer_email,
         p.name  AS product_name,   p.price AS product_price
  FROM orders o
  JOIN customers c ON o.customer_id = c.id
  JOIN products  p ON o.product_id  = p.id
  ORDER BY o.created_at DESC
`);
res.json(result.rows);
```

---

## Issue 4 — Race Condition on Inventory Decrement

**What:** Creating an order involves two separate non-atomic operations: reading inventory to check availability, then decrementing it. There is no transaction wrapping these steps.

**Where:** `backend/routes/orders.js` — `POST /` handler

```js
// Step 1 — read
const product = await pool.query('SELECT * FROM products WHERE id = $1', [product_id]);
if (product.inventory_count < quantity) { return res.status(400)... }

// Step 2 — decrement (separate query, no transaction!)
await pool.query('UPDATE products SET inventory_count = inventory_count - $1 WHERE id = $2', [quantity, product_id]);
```

**Why it matters:** Two simultaneous requests for the last item in stock can both pass the inventory check and both decrement — resulting in negative inventory and overselling an out-of-stock product.

**How to fix:** Wrap the entire operation in a database transaction with a row lock:

```js
const client = await pool.connect();
try {
  await client.query('BEGIN');
  const productResult = await client.query(
    'SELECT * FROM products WHERE id = $1 FOR UPDATE', [product_id]
  );
  const product = productResult.rows[0];
  if (!product) return res.status(404).json({ error: 'Product not found' });
  if (product.inventory_count < quantity) return res.status(400).json({ error: 'Insufficient inventory' });

  const total_amount = product.price * quantity;
  const orderResult = await client.query(
    `INSERT INTO orders (customer_id, product_id, quantity, total_amount, shipping_address, status)
     VALUES ($1, $2, $3, $4, $5, 'pending') RETURNING *`,
    [customer_id, product_id, quantity, total_amount, shipping_address]
  );
  await client.query(
    'UPDATE products SET inventory_count = inventory_count - $1 WHERE id = $2',
    [quantity, product_id]
  );
  await client.query('COMMIT');
  res.json(orderResult.rows[0]);
} catch (err) {
  await client.query('ROLLBACK');
  res.status(500).json({ error: 'Failed to create order' });
} finally {
  client.release();
}
```

---

## Issue 5 — Global Error Handler Returns HTTP 200 for All Errors

**What:** The Express global error handler always responds with HTTP `200` and `{ success: true }` regardless of the actual error.

**Where:** `backend/index.js` — global error handler middleware

```js
app.use((err, req, res, next) => {
  console.log('Something happened');
  res.status(200).json({ success: true });
});
```

**Why it matters:** The frontend can never detect that an error occurred — every failed request looks like a success. This makes debugging nearly impossible and silently hides production errors.

**How to fix:**
```js
app.use((err, req, res, next) => {
  console.error('Unhandled error:', err);
  res.status(err.status || 500).json({
    error: err.message || 'Internal server error'
  });
});
```

---

## Issue 6 — No Database Healthcheck — Backend Crashes on Boot

**What:** The backend uses `depends_on: db` which only waits for the container to start, not for PostgreSQL to be ready to accept connections.

**Where:** `docker-compose.yml` — `backend` service

```yaml
backend:
  depends_on:
    - db   # only waits for container start, not DB readiness
```

**Why it matters:** PostgreSQL takes a few seconds to initialise. The backend tries to connect during this window, fails, and crashes. The app won't work on a fresh `docker compose up` without manual restarts.

**How to fix:**
```yaml
db:
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U admin -d orderdb"]
    interval: 5s
    timeout: 5s
    retries: 5

backend:
  depends_on:
    db:
      condition: service_healthy
```

---

## Issue 7 — No Order Status Transition Validation

**What:** The `PATCH /api/orders/:id/status` endpoint accepts any status value with no validation of allowed values or valid transitions.

**Where:** `backend/routes/orders.js` — `PATCH /:id/status` handler

```js
const { status } = req.body;
// no validation
await pool.query('UPDATE orders SET status = $1 ...', [status, req.params.id]);
```

**Why it matters:** An order can be set to any arbitrary string, or moved backwards (e.g. `delivered` → `pending`), corrupting business logic and reporting.

**How to fix:**
```js
const VALID_TRANSITIONS = {
  pending:   ['confirmed', 'cancelled'],
  confirmed: ['shipped',   'cancelled'],
  shipped:   ['delivered'],
  delivered: [],
  cancelled: [],
};
const current = await pool.query('SELECT status FROM orders WHERE id = $1', [req.params.id]);
const currentStatus = current.rows[0]?.status;
if (!VALID_TRANSITIONS[currentStatus]?.includes(status)) {
  return res.status(400).json({ error: `Cannot transition from ${currentStatus} to ${status}` });
}
```

---

## Issue 8 — CORS Wildcard in Production

**What:** The backend uses `cors()` with no configuration, allowing requests from any origin.

**Where:** `backend/index.js`

```js
app.use(cors()); // allows ALL origins
```

**Why it matters:** Any website can make requests to this API on behalf of a user. In production this should be locked to the frontend's domain only.

**How to fix:**
```js
app.use(cors({
  origin: process.env.ALLOWED_ORIGIN || 'http://localhost:3000'
}));
```

---

## Issue 9 — No Error Handling on Frontend API Calls

**What:** Every function in `frontend/src/api/index.js` calls `res.json()` without first checking `res.ok`.

**Where:** `frontend/src/api/index.js` — all fetch functions

```js
export async function fetchOrders() {
  const res = await fetch(`${API_BASE}/orders`);
  return res.json(); // no res.ok check
}
```

**Why it matters:** If the server returns a 500 or 404, the frontend silently receives an error object and renders a blank screen with no feedback to the user.

**How to fix:**
```js
export async function fetchOrders() {
  const res = await fetch(`${API_BASE}/orders`);
  if (!res.ok) throw new Error(`Failed to fetch orders: ${res.status}`);
  return res.json();
}
```

---

## Issue 10 — Array Index Used as Key on Sortable List

**What:** The orders table uses the array index as the React `key` prop on a list that can be re-sorted.

**Where:** `frontend/src/components/OrderList.js`

```js
{sortedOrders.map((order, index) => (
  <tr key={index}>
))}
```

**Why it matters:** When the list is sorted, React uses the key to track which row is which. Using the index causes React to re-render wrong rows and potentially lose dropdown state.

**How to fix:**
```js
{sortedOrders.map((order) => (
  <tr key={order.id}>
))}
```

---

## Issue 11 — No Loading or Error State in OrderList

**What:** The orders list has no loading indicator and no error handling — if the API fails the screen is just blank with no message.

**Where:** `frontend/src/components/OrderList.js` — `useEffect`

```js
useEffect(() => {
  fetchOrders().then(data => setOrders(data)); // no catch, no loading state
}, []);
```

**How to fix:**
```js
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);

useEffect(() => {
  fetchOrders()
    .then(data => setOrders(data))
    .catch(() => setError('Failed to load orders'))
    .finally(() => setLoading(false));
}, []);
```

---

## Issue 12 — Missing useEffect Dependency in CreateOrder

**What:** A `useEffect` that uses `selectedProduct` is missing it from the dependency array.

**Where:** `frontend/src/components/CreateOrder.js`

```js
useEffect(() => {
  if (selectedProduct) {
    const product = products.find(p => p.id === parseInt(selectedProduct));
    setSelectedProductData(product);
  }
}, [products]); // selectedProduct missing!
```

**Why it matters:** When the user changes product selection the effect doesn't re-run, so the product info panel shows stale data.

**How to fix:**
```js
}, [products, selectedProduct]);
```

---

## Issue 13 — Search Input Not URL Encoded

**What:** The customer search query is appended to the URL without encoding.

**Where:** `frontend/src/api/index.js` — `searchCustomers`

```js
const res = await fetch(`${API_BASE}/customers/search?name=${name}`);
```

**Why it matters:** Special characters like `&`, `=`, or spaces will break the URL and produce unexpected or incorrect results.

**How to fix:**
```js
const res = await fetch(`${API_BASE}/customers/search?name=${encodeURIComponent(name)}`);
```

---

## Summary Table

| # | Issue | File | Category | Severity |
|---|-------|------|----------|----------|
| 1 | SQL Injection in customer search | `routes/customers.js` | Security | Critical |
| 2 | Hardcoded DB credentials | `config/db.js`, `docker-compose.yml` | Security | High |
| 3 | N+1 queries in GET /orders | `routes/orders.js` | Performance | High |
| 4 | Race condition on inventory decrement | `routes/orders.js` | Data Integrity | High |
| 5 | Error handler returns 200 for all errors | `index.js` | Correctness | Medium |
| 6 | No DB healthcheck, backend crashes on boot | `docker-compose.yml` | Reliability | Medium |
| 7 | No order status transition validation | `routes/orders.js` | Correctness | Medium |
| 8 | CORS wildcard in production | `index.js` | Security | Medium |
| 9 | No error handling on frontend API calls | `api/index.js` | Correctness | Medium |
| 10 | Array index used as key on sortable list | `components/OrderList.js` | Correctness | Low |
| 11 | No loading/error state in OrderList | `components/OrderList.js` | UX | Low |
| 12 | Missing useEffect dependency in CreateOrder | `components/CreateOrder.js` | Correctness | Low |
| 13 | Search input not URL encoded | `api/index.js` | Correctness | Low |