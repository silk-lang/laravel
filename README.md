# Laravel for Silk

A web framework for [Silk](https://github.com/silk-lang/silk) in the style of Laravel: routes, middleware,
sessions, validation, a query builder, migrations, views and Inertia. It is a port of
[laravel/rust-framework](https://github.com/laravel/rust-framework) 0.5.0, and an application compiles
to one native program.

This is a community project. It is not affiliated with or endorsed by Laravel.

```silk
import laravel { App, Context, Error, Json, Request, Response, Routes, run }

fn hello(req: &mut Request, ctx: &Context) -> Result<Response, Error> {
  _ = ctx
  var out = Json.object(req.alloc)
  out.string("hello", match req.param("name") { .Some(name) => name, .None => "world" })
  return Response.json(req.alloc, 200, out)
}

fn api(r: &mut Routes) -> Result<bool, Error> {
  return r.get("/hello/{name}", "hello", hello)
}

fn main(argc: i32, argv: **u8) -> i32 {
  return run(argc, argv, { .api = .Some(api) })
}
```

## Start an application

You need Silk and SQLite 3. The tests run on Linux x86-64 with Silk release `11707-89fe9cefcced`:

```sh
curl -fsSL https://releases.silklang.org/install.sh | sh -s -- --release 11707-89fe9cefcced
```

[`starter/`](starter) is a small journal with pages, a comment form and a JSON API. Run it as it is:

```sh
git clone https://github.com/silk-lang/laravel.git
cd laravel/starter
cp .env.example .env
silk run -- key:generate
silk run -- migrate --seed
silk run -- serve
```

Then open <http://127.0.0.1:8000>. The seeder prints a token for the API:

```sh
curl -H "Authorization: Bearer <token>" http://127.0.0.1:8000/api/me
```

To make it your own, copy `starter/` out of this repository and change the dependency in its
`silk.toml` to a commit of this repository, written in full:

```toml
[dependencies]
laravel = { git = "https://github.com/silk-lang/laravel.git", rev = "<commit>" }
```

`silk build --target journal-release` makes an optimized program at `.silk-cache/out/journal-release`.
To deploy, copy it with `resources/` and set the variables of `.env` on the server.

## Commands

Every application has these. Run them with `silk run -- <command>`.

| Command | What it does |
| --- | --- |
| `serve` | Starts the server. Takes `--host`, `--port` and `--workers`. |
| `migrate` | Runs the migrations that haven't run yet. `--seed` seeds after. |
| `migrate:status` | Lists the migrations and whether they ran. |
| `migrate:fresh` | Drops every table and migrates again. |
| `db:seed` | Fills the database with example data. |
| `route:list` | Lists the routes with their names and middleware. |
| `key:generate` | Writes a new `APP_KEY` to `.env`. |

`migrate:fresh`, `db:seed` and `--seed` refuse to run in production unless you pass `--force`.

## What is in it

| Area | Included |
| --- | --- |
| HTTP | Routes with parameters, groups, names and signed links, CORS, trusted proxies, rate limits, security headers |
| Sessions | Encrypted cookies, flashed values, CSRF protection |
| Database | SQLite, query builder, transactions, migrations, pagination |
| Views | Templates with escaping, layouts, Inertia with partial reloads |
| Validation | Rules as in `required\|string\|max:120`, for JSON and forms, with Laravel's messages |
| Access tokens | Hashed bearer tokens and the `auth` middleware |
| Cache | Values with a lifetime, counters |

The [guide](docs/guide.md) shows how to use each one.

## What is missing

- SQLite is the only database.
- Sessions and the cache live in memory. A restart signs everyone out, and two servers don't share them.
- There is no password login, queue, mail, file storage, events or broadcasting.
- Static files and built Vite assets are not served. `vite()` in a view always prints that there is no manifest.
- Templates have no `include` or `extends`. Use a [layout](docs/guide.md#views).
- Inertia pages always get an empty `errors` prop.
- There is no TLS. Put a proxy in front and list it in `TRUSTED_PROXIES`.
- Encryption is AES-256-CBC in software and doesn't use the CPU's AES instructions.

## Work on the framework

```sh
silk test                    # the framework
(cd starter && silk test)    # the starter application
silk fmt src starter/src
```

`src/lib.silk` lists everything an application can import.

## License

[MIT](LICENSE). The projects that this one ports are credited in [NOTICES.md](NOTICES.md).
