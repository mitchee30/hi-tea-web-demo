# Hi Tea

An online ordering system for a small bubble tea shop: a customer site, a live dashboard for staff, menu management, QR codes for table ordering, and Stripe payments. Hi Tea is a made-up shop. Everything shop-specific is in one config file, so it can be reused for a real one.

Demo (front end only): https://mitchee30.github.io/hi-tea-web-demo/

中文说明在[下面](#中文)。

## What it does

Customers can:
- build a drink with an animated cup (tea base, toppings, foam), pick from the menu, or spin a wheel
- check out with a pickup time and follow the order live (received, making, ready), with a sound and notification when it's ready
- pay at the counter or online with Stripe (test mode)
- scan a table QR code to order to their table
- switch between English and Chinese
- collect stamps by phone number (10 stamps = a free drink) and use promo codes
- install the site as an app (PWA)

Staff (`/admin.html`, PIN login) get a live order board, can move orders forward with one tap, edit the menu without touching code, manage promo codes and stamp cards, and print table QR codes.

## Stack

Vanilla JS + SVG + CSS on the front end, Node.js + Express + SQLite (better-sqlite3) on the back end, WebSocket (`ws`) for live updates, Stripe Checkout with a signed webhook. Tests use `node:test` and run in GitHub Actions before each deploy.

## Some details

- The server recalculates every price and never trusts the totals from the browser. Money is stored in integer cents. Browser and server share the same `pricing.js`.
- Customers can only see their own order (a random token from checkout), and the public view hides phone numbers.
- Order status can only move forward, or be cancelled.
- Times use the shop's time zone (`America/Toronto`), not the server's.
- Ordering and login are rate limited, and the PIN check is constant-time.
- If Stripe is down, the order falls back to pay-at-counter instead of failing.
- The service worker never caches `/api`, the WebSocket or the staff dashboard.

## Run locally

Needs Node.js 20.12+.

```bash
npm install
cp .env.example .env     # set ADMIN_PIN
npm start
```

- Customer site: http://localhost:3000
- Staff dashboard: http://localhost:3000/admin.html (PIN from `.env`, default `1234`)
- Tests: `npm test`

Fun way to try it: open the customer site on your phone (same Wi-Fi, your computer's IP) and the dashboard on your laptop, then place an order.

### Stripe (test mode)

Put a test secret key from the Stripe dashboard in `.env` as `STRIPE_SECRET_KEY` and restart. "Pay online" then shows up at checkout. Use card `4242 4242 4242 4242`, any future date and any CVC. For production, add a webhook for `checkout.session.completed` at `https://YOUR-SITE/api/stripe/webhook` and set `STRIPE_WEBHOOK_SECRET`.

## Deploy

- Full version on Render: New -> Blueprint -> this repo (uses `render.yaml`). On the free plan the disk isn't persistent, so the database resets on every restart. Fine for a demo; a real shop needs a persistent disk and `DB_PATH` set.
- Demo on GitHub Pages: Settings -> Pages -> Source: GitHub Actions. Every push to `main` runs the tests and publishes `public/`. Without a back end the site switches to demo mode (menu from the config, orders stay on the device).

## Using it for another shop

Edit `public/shop.config.json`: name, address, time zone, tax, colours, hours, menu, promo codes, stamp card settings and which features are on. After the first start, the menu and promo codes are edited in the dashboard; delete `data/hitea.db` to reload them from the config. Replace `icons/` and `manifest.webmanifest` for the app icon.

The home page can also play a video frame by frame as you scroll. `tools/make-frames.sh` turns a clip into frames (needs ffmpeg); the options are explained at the top of the script.

## Layout

```
public/               front end (also the GitHub Pages demo)
  index.html          customer site
  admin.html          staff dashboard
  shop.config.json    the file to change for another shop
  pricing.js          price rules shared with the server
server/               routes, SQLite, WebSocket, Stripe, menu validation, opening hours
test/api.test.js
```

Wenbo Zhi, University of Waterloo (Electrical Engineering)

---

## 中文

给小奶茶店用的线上点单系统：顾客网站、店员实时后台、菜单管理、扫桌码点单和 Stripe 在线支付。Hi Tea 是虚构的店，跟店有关的东西都在一个配置文件里，换成真店只要改这个文件。

演示（只有前端）：https://mitchee30.github.io/hi-tea-web-demo/

### 功能

顾客可以自己调一杯（杯子动画会跟着变）、从菜单挑或者转转盘；结账选取餐时间，订单状态实时更新，做好了会响铃提醒；到店付或 Stripe 在线付；扫桌上二维码点单；中英文切换；用手机号集点（10 个换一杯）和用优惠码；可以装成 App（PWA）。

店员后台（`/admin.html`，PIN 登录）有实时订单看板，点一下推进订单状态；不用改代码就能改菜单；管理优惠码和集点卡；打印桌号二维码。

### 技术

前端原生 JS + SVG + CSS，后端 Node.js + Express + SQLite，WebSocket 做实时推送，支付用 Stripe Checkout。价格全部由服务器重算，金额用"分"存；顾客只能看到自己的订单；Stripe 挂了会自动改成到店付款。

### 本地运行

需要 Node.js 20.12 以上。

```bash
npm install
cp .env.example .env     # 改 ADMIN_PIN
npm start
```

顾客端 http://localhost:3000 ，后台 http://localhost:3000/admin.html （默认 PIN `1234`），测试 `npm test`。

Stripe 测试：把测试模式的 secret key 填进 `.env` 的 `STRIPE_SECRET_KEY`，重启后结账页就有在线支付，卡号用 `4242 4242 4242 4242`。

### 部署

完整版用 Render（New -> Blueprint），注意免费版重启会清空数据库。演示版用 GitHub Pages（Source 选 GitHub Actions），没有后端时网站自动进入演示模式。

### 给别的店用

改 `public/shop.config.json`（店名、地址、营业时间、菜单、优惠码等）。第一次启动后菜单在后台改；删掉 `data/hitea.db` 会重新从配置文件读菜单。
