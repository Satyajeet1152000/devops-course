# 1. What Microservices Are

Microservices are small, separate programs that work together as one application. Knowing them first makes it clear why containers became so popular.

## Two ways to build an online shop

**Monolith:** one program does everything.

```text
┌──────────── shop ────────────┐
│ products │ orders │ payments │ ──► one database
└──────────────────────────────┘
```

**Microservices:** each part is its own program, and they talk over the network.

```text
           ┌──► products ──► database
visitor ───┼──► orders   ──► database
           └──► payments ──► database
```

| | Monolith | Microservices |
| --- | --- | --- |
| Start a project | Easy | Harder |
| Deploy | Everything together | One service at a time |
| Handle more traffic | Copy the whole app | Copy only the busy service |
| One part crashes | Often the whole app stops | The other parts can continue |
| Find a problem | One log to read | Several logs, plus the network |
| Good for | Small teams, new products | Large apps with several teams |

A monolith is not a mistake. Many good products start that way and split later, only when there is a clear reason.

## Example: build two small services

This needs only Node.js.

```bash
mkdir -p ~/micro-demo && cd ~/micro-demo
echo '{ "type": "module" }' > package.json
```

`"type": "module"` allows `import` and `export` in the `.js` files of this folder.

`products.js`:

```js
import { createServer } from "node:http";

const products = { 1: { name: "Book", price: 300 }, 2: { name: "Pen", price: 20 } };

createServer((req, res) => {
  const product = products[req.url.split("/").pop()];
  res.writeHead(product ? 200 : 404, { "Content-Type": "application/json" });
  res.end(JSON.stringify(product || { error: "Product not found" }) + "\n");
}).listen(4001, () => console.log("products on port 4001"));
```

`orders.js`:

```js
import { createServer } from "node:http";

const productsUrl = process.env.PRODUCTS_URL || "http://localhost:4001";

createServer(async (req, res) => {
  const reply = (status, data) => {
    res.writeHead(status, { "Content-Type": "application/json" });
    res.end(JSON.stringify(data) + "\n");
  };

  if (req.url === "/health") return reply(200, { status: "ok" });

  const id = req.url.split("/").pop();
  try {
    const answer = await fetch(`${productsUrl}/products/${id}`, {
      signal: AbortSignal.timeout(2000),
    });
    if (!answer.ok) return reply(404, { error: "Unknown product" });

    const product = await answer.json();
    reply(200, { order: product.name, total: product.price });
  } catch {
    reply(503, { error: "Products service is not available" });
  }
}).listen(4002, () => console.log("orders on port 4002"));
```

Start both:

```bash
node products.js &
node orders.js &
sleep 1
curl http://localhost:4002/orders/1
```

```text
{"order":"Book","total":300}
```

The orders service does not know the price. It asked the products service over HTTP.

## Example: one service stops

```bash
pkill -f "node products.js"

curl http://localhost:4002/orders/1
curl http://localhost:4002/health
```

```text
{"error":"Products service is not available"}
{"status":"ok"}
```

The orders service is still alive and gives a clear answer. That happens only because the code has a **timeout** and handles the error. In microservices, every network call can fail, so every call needs this care.

Clean up:

```bash
pkill -f "node orders.js"
```

## Why this leads to containers

Imagine ten services:

- One needs Node.js 26, another needs Node.js 22, and a third needs Python.
- Each must be installed, started and updated separately.
- Two of them want to use port 3000.

Installing all of that on one server by hand quickly becomes a mess. A **container** packs each service with its own version of everything:

```text
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ products    │ │ orders      │ │ reports     │
│ Node.js 26  │ │ Node.js 22  │ │ Python 3    │
└─────────────┘ └─────────────┘ └─────────────┘
└────────────────── Docker ───────────────────┘
```

With many containers on many servers, something must start, restart and connect them. That is the job of **Kubernetes** in Units 9 and 10.

Containers are useful for a monolith too. The benefits do not depend on microservices.

## Practice

1. Start both services again and request product `9`. Which service decides the answer?
2. Start `orders.js` with `PRODUCTS_URL=http://localhost:5999`. What does `/orders/1` return, and why?
3. A team of two is building its first product. Which style fits better?

<details>
<summary>Answers</summary>

1. The products service returns `404`, and the orders service turns it into `Unknown product`.
2. `Products service is not available`, because nothing is listening on port 5999. Setting the address from outside is important in Docker, where addresses differ from a laptop.
3. A monolith. It is simpler to build, test and deploy.

</details>

## Summary

- Microservices split one application into small programs that talk over the network.
- They can be deployed and scaled separately, but there is more to run and more that can fail.
- Containers make it practical to run many services with different needs.

**Next:** [Containers vs Virtual Machines](02-containers-vs-virtual-machines.md)
