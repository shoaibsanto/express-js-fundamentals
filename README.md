# 🚀 Express.js বাংলা গাইড — সম্পূর্ণ বিগিনার ফ্রেন্ডলি টিউটোরিয়াল

> **Express.js** হলো Node.js-এর একটি ছোট কিন্তু শক্তিশালী web framework। এটি দিয়ে সহজে web server এবং API তৈরি করা যায়।

---

## 📚 সূচিপত্র

- [express() — মূল ফাংশন](#-express--মূল-ফাংশন)
- [Built-in Methods](#-built-in-methods)
  - [express.json()](#expressejson)
  - [express.raw()](#expressraw)
  - [express.Router()](#expressrouter)
  - [express.static()](#expressstatic)
  - [express.text()](#expresstext)
  - [express.urlencoded()](#expressurlencoded)
- [Application (app)](#-application-app)
  - [Properties](#-properties)
  - [Events](#-events)
  - [Methods](#-methods)

---

## 🟢 `express()` — মূল ফাংশন

`express()` ফাংশনটি call করলে একটি Express **application object** তৈরি হয়। এই object-কেই সবাই `app` নামে চেনে।

```js
const express = require('express');
const app = express(); // এখানে app মানে পুরো আমাদের application
```

> **সহজ ভাষায়:** `express()` হলো একটি কারখানা — এটি call করলে একটি নতুন web app তৈরি হয়। এই app দিয়েই আমরা route, middleware, server সব কিছু পরিচালনা করি।

---

## 🔧 Built-in Methods

### `express.json()`

Client (browser/Postman) থেকে **JSON ফরম্যাটে** data পাঠালে সেটা পড়ার জন্য এই middleware ব্যবহার করতে হয়।

```js
app.use(express.json());

app.post('/user', (req, res) => {
  console.log(req.body); // { name: "Shoaib", age: 25 }
  res.send('Data received!');
});
```

> **সহজ ভাষায়:** কেউ যদি তোমাকে JSON চিঠি পাঠায়, `express.json()` সেই চিঠি খুলে `req.body`-তে রেখে দেয়। এটা ছাড়া `req.body` undefined থাকবে।

---

### `express.raw()`

Client থেকে **raw binary data** (যেমন Buffer) পাঠালে সেটা পড়তে ব্যবহার হয়।

```js
app.use(express.raw({ type: 'application/octet-stream' }));

app.post('/upload', (req, res) => {
  console.log(req.body); // Buffer data
  res.send('Raw data received!');
});
```

> **সহজ ভাষায়:** কেউ যদি একটি ফাইল বা binary data পাঠায় (text বা JSON নয়), `express.raw()` সেটা `req.body`-তে Buffer হিসেবে রাখে।

---

### `express.Router()`

বড় application-এ route গুলো আলাদা ফাইলে সাজিয়ে রাখার জন্য **mini-app** তৈরি করতে ব্যবহার হয়।

```js
// routes/userRoutes.js
const router = express.Router();

router.get('/', (req, res) => res.send('All users'));
router.post('/create', (req, res) => res.send('User created'));

module.exports = router;

// app.js
const userRoutes = require('./routes/userRoutes');
app.use('/users', userRoutes);
// এখন /users এবং /users/create কাজ করবে
```

> **সহজ ভাষায়:** `express.Router()` হলো একটি ছোট sub-application। বড় project-এ `/users`, `/products`, `/orders` — এগুলো আলাদা ফাইলে ভাগ করে রাখতে Router ব্যবহার করা হয়। এতে code পরিষ্কার থাকে।

---

### `express.static()`

কোনো **folder-এর ফাইল** (HTML, CSS, image, JS) সরাসরি browser-এ serve করতে ব্যবহার হয়।

```js
app.use(express.static('public'));
// এখন public/index.html → http://localhost:3000/index.html
// public/style.css  → http://localhost:3000/style.css
```

> **সহজ ভাষায়:** তোমার `public` ফোল্ডারে যা আছে, সেগুলো browser সরাসরি দেখতে পারবে। এটা দিয়েই HTML পেজ, ছবি, CSS serve করা হয়।

---

### `express.text()`

Client থেকে **plain text** পাঠালে সেটা পড়তে ব্যবহার হয়।

```js
app.use(express.text());

app.post('/message', (req, res) => {
  console.log(req.body); // "Hello, World!"
  res.send('Text received!');
});
```

> **সহজ ভাষায়:** কেউ যদি সাধারণ text (JSON বা binary নয়) পাঠায়, `express.text()` সেটা string হিসেবে `req.body`-তে রাখে।

---

### `express.urlencoded()`

HTML `<form>` থেকে submit করা data পড়তে ব্যবহার হয়।

```js
app.use(express.urlencoded({ extended: true }));

app.post('/login', (req, res) => {
  console.log(req.body); // { username: "shoaib", password: "1234" }
  res.send('Login successful!');
});
```

> **সহজ ভাষায়:** Browser-এর form submit করলে data URL-encoded ফরম্যাটে আসে। `express.urlencoded()` সেটা সহজে পড়তে সাহায্য করে। `extended: true` দিলে complex object-ও parse করা যায়।

---

## 📦 Application (app)

`const app = express()` করার পর যে object পাওয়া যায়, সেটাই **Application object**।

---

## 🏷️ Properties

### `app.locals`

Application-এর **global variable** রাখার জায়গা। সব route এবং template থেকে access করা যায়।

```js
app.locals.siteName = 'Khan IT';
app.locals.version = '1.0.0';

app.get('/', (req, res) => {
  console.log(app.locals.siteName); // "Khan IT"
  res.send('Hello from ' + app.locals.siteName);
});
```

> **সহজ ভাষায়:** `app.locals` হলো application-এর সাধারণ diary। এখানে রাখা তথ্য পুরো app জুড়ে যেকোনো জায়গা থেকে পড়া যায়।

---

### `app.mountpath`

যখন একটি sub-app (Router) কোনো path-এ mount করা হয়, তখন সেই path জানতে `app.mountpath` ব্যবহার করা হয়।

```js
const admin = express();
admin.get('/', (req, res) => {
  console.log(admin.mountpath); // "/admin"
  res.send('Admin panel');
});

app.use('/admin', admin);
```

> **সহজ ভাষায়:** Sub-app নিজেই জানতে পারে সে কোন URL-এ বসানো আছে।

---

### `app.router`

Application-এর মূল Router object। এটি সরাসরি ব্যবহার খুব কম হয়, Express internally এটি manage করে।

---

## 📡 Events

### `mount`

যখন কোনো sub-app একটি parent app-এ mount করা হয়, তখন `mount` event fire হয়।

```js
const admin = express();

admin.on('mount', function(parent) {
  console.log('Admin app mounted on parent!');
  console.log('Parent app:', parent); // মূল app
});

app.use('/admin', admin);
```

> **সহজ ভাষায়:** Sub-app যখন main app-এর সাথে যুক্ত হয়, তখন সে একটি notification পায় — এটাই `mount` event।

---

## 🛠️ Methods

### `app.all()`

**সব ধরনের HTTP method** (GET, POST, PUT, DELETE...) একসাথে handle করে।

```js
app.all('/secret', (req, res) => {
  console.log('Someone accessed /secret via', req.method);
  res.send('Secret page!');
});
```

> **সহজ ভাষায়:** যেকোনো method দিয়ে `/secret`-এ request আসলে এই route কাজ করবে।

---

### `app.delete()`

HTTP **DELETE** request handle করে — সাধারণত কিছু মুছে ফেলতে।

```js
app.delete('/user/:id', (req, res) => {
  const userId = req.params.id;
  // database থেকে user মুছুন
  res.send(`User ${userId} deleted`);
});
```

> **সহজ ভাষায়:** কোনো কিছু delete করার route তৈরি করতে `app.delete()` ব্যবহার হয়।

---

### `app.disable()` এবং `app.disabled()`

Application-এর কোনো **setting বন্ধ** করতে `app.disable()`, আর সেটা বন্ধ আছে কিনা জানতে `app.disabled()` ব্যবহার হয়।

```js
app.disable('x-powered-by'); // header থেকে Express পরিচয় লুকাও

console.log(app.disabled('x-powered-by')); // true
```

> **সহজ ভাষায়:** `app.disable()` দিয়ে কোনো feature বন্ধ করা যায়, `app.disabled()` দিয়ে চেক করা যায় সেটা বন্ধ আছে কিনা।

---

### `app.enable()` এবং `app.enabled()`

কোনো **setting চালু** করতে `app.enable()`, আর চালু আছে কিনা জানতে `app.enabled()`।

```js
app.enable('trust proxy');

console.log(app.enabled('trust proxy')); // true
```

> **সহজ ভাষায়:** `app.enable()` দিয়ে কোনো feature চালু করা যায়, `app.enabled()` দিয়ে চেক করা যায় সেটা চালু আছে কিনা।

---

### `app.engine()`

Template engine (যেমন EJS, Pug, Handlebars) সেটআপ করতে ব্যবহার হয়।

```js
const ejs = require('ejs');
app.engine('html', ejs.renderFile); // .html ফাইলে EJS ব্যবহার করো
app.set('view engine', 'html');
```

> **সহজ ভাষায়:** Express-কে বলছো কোন template engine দিয়ে HTML render করতে হবে।

---

### `app.get()` (Route হিসেবে)

HTTP **GET** request handle করে — সাধারণত data দেখাতে।

```js
app.get('/', (req, res) => {
  res.send('Home page!');
});

app.get('/about', (req, res) => {
  res.send('About us page!');
});
```

> **সহজ ভাষায়:** Browser থেকে কোনো page খুললে GET request যায়। `app.get()` দিয়ে সেই request handle করা হয়।

---

### `app.get()` (Setting পড়তে)

Application-এর কোনো **setting-এর মান** পড়তে `app.get()` ব্যবহার হয়।

```js
app.set('port', 3000);

console.log(app.get('port')); // 3000
```

> **সহজ ভাষায়:** `app.set()` দিয়ে যা সেট করেছো, `app.get()` দিয়ে সেটা আবার পড়া যায়। (Route-এর `app.get()`-এর সাথে আলাদা!)

---

### `app.listen()`

Server চালু করে এবং নির্দিষ্ট **port-এ** connection listen করে।

```js
app.listen(3000, () => {
  console.log('Server running at http://localhost:3000');
});
```

> **সহজ ভাষায়:** এটাই server চালু করার মূল কমান্ড। এই line ছাড়া তোমার app কেউ access করতে পারবে না।

---

### `app.METHOD()`

`app.get()`, `app.post()`, `app.put()`, `app.delete()` — এগুলো সবই `app.METHOD()`-এর অংশ। HTTP method অনুযায়ী আলাদা আলাদা route তৈরি করা যায়।

```js
app.get('/products', (req, res) => res.send('Product list'));     // দেখা
app.post('/products', (req, res) => res.send('Product added'));   // যোগ করা
app.put('/products/:id', (req, res) => res.send('Updated'));      // আপডেট
app.delete('/products/:id', (req, res) => res.send('Deleted'));   // মুছুন
```

> **সহজ ভাষায়:** প্রতিটি HTTP method আলাদা কাজের জন্য — GET মানে দেখো, POST মানে যোগ করো, PUT মানে আপডেট করো, DELETE মানে মুছে ফেলো।

---

### `app.param()`

Route parameter (যেমন `:id`) আসার সময় **আগে থেকে কিছু কাজ** করতে ব্যবহার হয়।

```js
app.param('id', (req, res, next, id) => {
  console.log('ID parameter detected:', id);
  req.userId = id; // পরের route-এ পাঠানো
  next();
});

app.get('/user/:id', (req, res) => {
  res.send('User ID is: ' + req.userId);
});
```

> **সহজ ভাষায়:** যখনই কোনো route-এ `:id` আসবে, `app.param('id')` আগে সেটা intercept করবে। Validation বা database lookup করতে কাজে আসে।

---

### `app.path()`

Application-এর **mounted path** জানায়।

```js
const app = express();
const blog = express();

app.use('/blog', blog);

console.log(blog.path()); // "/blog"
```

> **সহজ ভাষায়:** Sub-app কোন path-এ বসানো আছে সেটা জানতে `app.path()` ব্যবহার করা হয়।

---

### `app.post()`

HTTP **POST** request handle করে — সাধারণত form submit বা data তৈরি করতে।

```js
app.post('/register', (req, res) => {
  const { name, email } = req.body;
  // database-এ save করুন
  res.send(`Welcome, ${name}!`);
});
```

> **সহজ ভাষায়:** Form submit বা নতুন কিছু তৈরি করার request POST method-এ আসে। `app.post()` দিয়ে সেটা handle করা হয়।

---

### `app.put()`

HTTP **PUT** request handle করে — সাধারণত data **আপডেট** করতে।

```js
app.put('/user/:id', (req, res) => {
  const { name } = req.body;
  // database আপডেট করুন
  res.send(`User ${req.params.id} updated to ${name}`);
});
```

> **সহজ ভাষায়:** কিছু edit/update করতে PUT request ব্যবহার হয়। `app.put()` সেটা handle করে।

---

### `app.render()`

Server-side **template render** করে HTML তৈরি করে (কিন্তু client-এ পাঠায় না)।

```js
app.render('email-template', { name: 'Shoaib' }, (err, html) => {
  if (err) throw err;
  console.log(html); // render হওয়া HTML string
  // email পাঠানোর কাজে ব্যবহার করো
});
```

> **সহজ ভাষায়:** Template থেকে HTML বানাতে চাও কিন্তু browser-এ পাঠাবে না (যেমন email body তৈরি) — তখন `app.render()` ব্যবহার হয়।

---

### `app.route()`

একই path-এর জন্য **একাধিক HTTP method** একসাথে সুন্দরভাবে লিখতে ব্যবহার হয়।

```js
app.route('/book')
  .get((req, res) => res.send('Get all books'))
  .post((req, res) => res.send('Add a book'))
  .put((req, res) => res.send('Update a book'));
```

> **সহজ ভাষায়:** একই URL-এ GET, POST, PUT — সব একসাথে লিখতে `app.route()` ব্যবহার করো। এটা code পরিষ্কার রাখে এবং repeat এড়ায়।

---

### `app.set()`

Application-এর **configuration সেট** করতে ব্যবহার হয়।

```js
app.set('port', 3000);
app.set('view engine', 'ejs');
app.set('views', './views'); // template folder
```

> **সহজ ভাষায়:** `app.set()` দিয়ে app-এর settings বা configuration করা হয়। `app.get()` দিয়ে সেটা পরে পড়া যায়।

---

### `app.use()`

**Middleware** যোগ করতে ব্যবহার হয়। Middleware হলো সেই function যা request এবং response-এর মাঝখানে কাজ করে।

```js
// সব route-এর জন্য middleware
app.use(express.json());

// নির্দিষ্ট path-এর জন্য middleware
app.use('/admin', (req, res, next) => {
  console.log('Admin area accessed!');
  next(); // পরের middleware বা route-এ যাও
});

// Sub-router mount করা
const userRouter = require('./routes/users');
app.use('/users', userRouter);
```

> **সহজ ভাষায়:** `app.use()` হলো Express-এর সবচেয়ে গুরুত্বপূর্ণ method। এটা দিয়ে middleware, router, এবং plugin সংযুক্ত করা হয়। Request আসলে `app.use()` দিয়ে যোগ করা সব middleware ক্রমানুসারে execute হয়।

---

## 🗂️ সংক্ষিপ্ত চিট শিট

| Method/Property | কী করে |
|---|---|
| `express()` | নতুন app তৈরি করে |
| `express.json()` | JSON body পড়ে |
| `express.raw()` | Binary data পড়ে |
| `express.Router()` | Mini router/sub-app তৈরি করে |
| `express.static()` | Static file serve করে |
| `express.text()` | Plain text body পড়ে |
| `express.urlencoded()` | Form data পড়ে |
| `app.locals` | Global variable রাখার জায়গা |
| `app.mountpath` | Sub-app-এর mounted path |
| `app.all()` | সব HTTP method handle করে |
| `app.get()` | GET request handle করে |
| `app.post()` | POST request handle করে |
| `app.put()` | PUT request handle করে |
| `app.delete()` | DELETE request handle করে |
| `app.use()` | Middleware/Router যোগ করে |
| `app.listen()` | Server চালু করে |
| `app.set()` | Setting সেট করে |
| `app.route()` | একই path-এ multiple method |
| `app.param()` | Route param interceptor |
| `app.render()` | Template → HTML (response ছাড়া) |

---

## ✅ একটি সম্পূর্ণ উদাহরণ

```js
const express = require('express');
const app = express();

// Middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static('public'));

// Global variable
app.locals.appName = 'My First Express App';

// Routes
app.get('/', (req, res) => {
  res.send(`Welcome to ${app.locals.appName}`);
});

app.post('/users', (req, res) => {
  const { name, email } = req.body;
  res.json({ message: 'User created!', user: { name, email } });
});

app.put('/users/:id', (req, res) => {
  res.send(`User ${req.params.id} updated`);
});

app.delete('/users/:id', (req, res) => {
  res.send(`User ${req.params.id} deleted`);
});

// Server চালু
app.listen(3000, () => {
  console.log('🚀 Server running at http://localhost:3000');
});
```

---

## 📌 গুরুত্বপূর্ণ টিপস

- **Middleware সবসময় route-এর আগে লিখতে হয়।**
- `next()` না ডাকলে request সেখানেই আটকে যাবে।
- `express.json()` ছাড়া POST body পাওয়া যাবে না।
- বড় project-এ অবশ্যই `express.Router()` ব্যবহার করো।
- `app.use()` দিয়ে error handler সবার শেষে যোগ করো।

---

*এই গাইডটি Express.js-এর official documentation অবলম্বনে বাংলায় লেখা হয়েছে।*
*আরও জানতে: [expressjs.com](https://expressjs.com)*
