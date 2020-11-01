
## First Serverless Function with Netlify

Buat file `netlify.toml` pada direktori utama

```toml
[build]
  functions = "functions"
```

- `"functions"` adalah direktori function (bisa menggunakan nama lain)

### Hello, world! 

`functions/hello.js`

```js
exports.handler = function (event, context, callback) {
  callback(null, {
    statusCode: 200,
    body: "Hello World"
  });
};
```

Running menggunakan netlify cli:

```bash
ntl dev
```

Akses function yang baru saja dibuat pada url:

- `http://localhost:8888/.netlify/functions/hello`

### Hello, world! (async version)

Dengan `async`, kita bisa mengembalikan respon daripada berurusan dengan `callback`.

```js
exports.handler = async (event, context) => {
  return {
    statusCode: 200,
    body: "Hello World (Async)"
  };
};
```

Atau bisa juga seperti ini:

```js
exports.handler = async () => {
  return {
    statusCode: 200,
    body: "Hello World (Async)"
  };
};
```

### Merubah url API dengan redirect

Pada `netlify.toml`, tambahkan `[[redirects]]`:

```toml
[build]
  functions = "functions"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/:splat"
  status = 200
```
- https://docs.netlify.com/routing/overview/

Sekarang coba akses url pada `http://localhost:8888/api/hello`.
