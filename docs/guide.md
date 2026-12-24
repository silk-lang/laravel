# Guide

The examples come from the [starter application](../starter). Everything is imported from `laravel`.

- [The application](#the-application)
- [Settings](#settings)
- [Routes and middleware](#routes-and-middleware)
- [Requests and responses](#requests-and-responses)
- [Validation](#validation)
- [Database](#database)
- [Views](#views)
- [Inertia](#inertia)
- [Sessions](#sessions)
- [Access tokens](#access-tokens)
- [Cache](#cache)
- [Tests](#tests)

## The application

An `App` says what the application is made of. Every field is optional.

```silk
pub fn journal() -> App {
  return {
    .web = .Some(pages.routes),
    .api = .Some(api.routes),
    .migrations = MIGRATIONS[..],
    .seed = .Some(seed),
  }
}
```

- `web` routes get encrypted cookies, sessions and CSRF protection.
- `api` routes start with `/api` and answer errors as JSON.
- `configure` changes settings after the environment is read.
- `provide` adds services of your own to the container.

`run(argc, argv, journal())` gives the program its commands. The program looks for `.env` and `resources/`
in the current directory, or in `APP_BASE_PATH` when that is set.

`GET /up` answers 200 while the server runs, for health checks.

## Settings

Settings come from the environment and from `.env`. The environment wins.

| Name | Default | Meaning |
| --- | --- | --- |
| `APP_KEY` | none | Encrypts cookies and signs links. `key:generate` makes one. |
| `APP_NAME` | `Laravel` | Shown as `app_name` in views. |
| `APP_ENV` | `production` | Commands that delete data ask for `--force` in `production`. |
| `APP_DEBUG` | `false` | Shows the text of unexpected errors in responses. Keep it off in production. |
| `APP_URL` | `http://127.0.0.1:8000` | Used by `url()` in views. Cookies are `Secure` when it starts with `https://`. |
| `DB_DATABASE` | `database/database.sqlite` | A file, or `:memory:`. |
| `SESSION_COOKIE` | `laravel_session` | Name of the session cookie. |
| `SESSION_LIFETIME` | `120` | Minutes a session lasts without a visit. |
| `CACHE_PREFIX` | `laravel:` | Put before every cache key. |
| `INERTIA_VERSION` | empty | Change it when your assets change. |
| `TRUSTED_PROXIES` | none | Proxies whose `X-Forwarded-*` headers count: addresses, IPv4 ranges or `*`. |
| `CORS_PATHS` | `api/*` | Paths that answer other origins. |
| `CORS_ALLOWED_ORIGINS` | `*` | Origins separated by commas, or `*`. |
| `CORS_MAX_AGE` | `0` | Seconds that browsers remember a preflight answer. |
| `CORS_CREDENTIALS` | `false` | Lets other origins send cookies. |

Read settings of your own in `configure`, from the `Env` it receives.

## Routes and middleware

```silk
pub fn routes(r: &mut Routes) -> Result<bool, Error> {
  _ = try r.get("/", "home", home)
  _ = try r.get("/articles/{slug}", "articles.show", show)
  _ = try r.with("throttle:10,1").post("/articles/{slug}/comments", "articles.comment", comment)
  r.fallback(missing)
  return .Ok(true)
}
```

A route takes a path, a name and a handler. There are `get`, `post`, `put`, `patch`, `delete` and `any`.
`with` adds middleware to the next route. A group adds a prefix and middleware to every route up to `end`:

```silk
var signedIn: [1]str = { "auth" }
_ = try r.group("/account", signedIn[..])
_ = try r.get("/me", "account.me", me)
_ = try r.end()
```

| Middleware | What it does |
| --- | --- |
| `auth` | Lets a request through only with a valid [access token](#access-tokens). |
| `signed` | Lets a request through only when its address was made by `signedRoute`. |
| `throttle:10,1` | Allows 10 requests a minute from one address. |

Middleware of your own is a function. Name it with `alias`, then use the name in `with` and `group`.
`append("web", stamp)` runs it on every `web` route instead.

```silk
fn stamp(req: &mut Request, next: &mut Next, ctx: &Context) -> Result<Response, Error> {
  _ = ctx
  var res = try next.run(req)
  _ = try res.addHeader("x-stamp", "yes")
  return .Ok(res)
}
```

```silk
_ = try r.alias("stamp", stamp)
_ = try r.with("stamp").get("/cards", "cards", cards)
```

A misspelled name stops the application when it starts, so a route is never left open by mistake.

`route` and `routeUrl` make the path and the full address of a named route. `signedRoute` makes one that
nobody can change, with an optional time when it stops working.

## Requests and responses

A handler gets a request and a context, and returns a response or an error.

```silk
fn show(req: &mut Request, ctx: &Context) -> Result<Response, Error> {
  var a = req.alloc
  var out = Json.object(a)
  out.string("id", match req.param("id") { .Some(id) => id, .None => "" })
  out.beginArray("tags")
  out.string("", "new")
  out.end()
  return Response.json(a, 200, out)
}
```

- `req.param`, `req.queryParam`, `req.header` and `req.cookie` read one value. Path values are already decoded.
- `req.loadInput` gives the body, from JSON or a form. Spaces around strings are trimmed and empty strings become null.
- `Response` has `text`, `html`, `json`, `redirect` and `empty`.
- `ctx.nowSecs` is the time of the request, in Unix seconds.
- `ctx.encrypter()` encrypts and decrypts strings with `APP_KEY`.

Return an `Error` to stop: `Error.notFound(a, "Article not found.")`, `badRequest`, `unauthorized`,
`forbidden` or `unprocessable`. The answer is JSON for API routes and for clients that ask for it, and a
page otherwise. Unexpected errors go to the server's log, and the visitor sees only "Server Error".

## Validation

```silk
const COMMENT: [2]Field = {
  { .name = "author", .rules = "required|string|max:60" },
  { .name = "body", .rules = "required|string|max:2000" },
}
```

```silk
var form = try check(req, COMMENT[..])
if (form.failed()) return invalid(a, &form.errors)
_ = try row.setStr("author", form.string("author"))
```

`invalid` answers 422 with the messages of each field, in the format that Laravel clients expect. For a page,
`form.messages(a)` gives the first message of each field. `form.data()` holds only fields that have rules.

The rules are `required`, `nullable`, `sometimes`, `string`, `integer`, `numeric`, `boolean`, `array`,
`email`, `url`, `alpha_dash`, `in`, `min`, `max` and `between`. A field name reaches into an object with
a dot, as in `author.email`.

## Database

A migration creates or changes tables. Each one runs once, inside a transaction.

```silk
fn createArticles(a: AllocRef, conn: &Connection) -> Result<bool, Error> {
  var t = try Blueprint.new(a, "articles")
  _ = try t.id()
  _ = try t.foreignId("user_id")
  _ = try t.constrainedCascade()
  _ = try t.string("title")
  _ = try t.text("body")
  _ = try t.timestamps()
  return applyBlueprint(conn, &t)
}

pub const MIGRATIONS: [1]Migration = {
  { .name = "0001_create_articles", .up = createArticles },
}
```

`connection` gives the connection of the current thread. Lock it only while you use it.

```silk
var db = try connection(ctx)
var guard = db.get().lock()

var q = try QueryBuilder.table(a, "articles")
_ = try q.whereEqStr("tag", "garden")
_ = try q.orderBy("id", SortDir.Desc)
q.limit(10)
var rows = try q.get(a, guard.getMut())
```

- `first`, `count`, `sum` and `aggregate` read. `insert`, `update` and `delete` write, with values from `setStr`, `setI64` and `setNull`.
- Values are always bound, never pasted into the SQL. `whereOrContains` treats `%` and `_` as plain text.
- `paginate` returns one page with links, as Laravel's paginator does.
- `rowToJDoc` and `rowsToJDoc` turn rows into JSON. Add them with `out.value("article", &doc)`.
- `guard.getMut().beginTx()` starts a transaction. It is undone unless you call `commit`.

## Views

`resources/views/articles/show.html` is the view `articles.show`. Views are read when the application
starts, so an error in one is found then.

```silk
var data = Json.object(a)
data.string("title", "Latest articles")
data.value("articles", &list)
return viewIn(req, ctx, "layouts.main", "home", data)
```

```html
{% for article in articles %}
  <h2>{{ article.title }}</h2>
{% else %}
  <p>Nothing here yet.</p>
{% endfor %}
```

`viewIn` puts the view in the variable `content` of a layout. `view` renders one without a layout. The
language is a part of Jinja: `if`, `for`, `set` and the filters `default`, `escape`, `safe`, `upper`,
`lower`, `trim`, `length`, `truncate`, `date` and `js`. Values are escaped unless you use `safe`.

A form needs `{{ csrf_field() }}`. A variable that may be missing needs `default`, as in
`{{ old.author | default("") }}`, because printing a missing one is an error.

## Inertia

```silk
var props = Json.object(a)
props.integer("count", 3)
return inertia(req, ctx, "Welcome", "Hello", props)
```

The first visit renders the view `app`, which holds `{{ inertia_head }}` and `{{ inertia }}`. Later visits
get JSON. Partial reloads and version changes work as the Inertia protocol says. Every page also gets
`errors`, `name`, `status` and `head`.

## Sessions

`sessionPut` and `sessionGetOwned` write and read a value of the visitor. `sessionFlash` keeps one for the
next request only, which suits a message after a redirect:

```silk
_ = try sessionFlash(req, "status", "Thanks, your comment is up.")
return Response.redirect(a, 303, back.asStr())
```

For a sign-in of your own, call `sessionRegenerate(req)` when the visitor signs in and
`sessionInvalidate(req)` when they leave.

Sessions exist only for `web` routes, and requests that change data there need a CSRF token. Send it as
`_token` in a form, or send back the `XSRF-TOKEN` cookie in the `X-XSRF-TOKEN` header, as Axios does.

## Access tokens

Add `createTokensTable` to your migrations, after a table `users` with `id`, `name` and `email`.

```silk
{ .name = "0002_create_personal_access_tokens", .up = createTokensTable },
```

`createToken(a, conn, userId, "laptop", "[]", now)` returns a token. The database keeps only its hash, so
show the token right away. Clients send it as `Authorization: Bearer <token>`. In a route with `auth`,
`getRequestAuthUser(req)` gives the user, with the `abilities` of the token for you to check.

## Cache

```silk
var cache = try cacheOf(ctx)
cache.put("weather", "sunny", 300, ctx.nowSecs)
var hit = cache.get(a, "weather", ctx.nowSecs)
```

The third argument of `put` is a lifetime in seconds. `add`, `increment`, `forget` and `flush` work as in Laravel.

## Tests

`TestClient` sends requests to an application without a network. It keeps cookies like a browser and sends the
CSRF token by itself.

```silk
var c = TestClient.new(a, &app)
var page = try c.get("/")
expectEqual(page.status, 200)
var sent = try c.form("/articles/hello/comments", "author=Bo&body=Lovely")
expectEqual(sent.status, 303)
```

`c.now` is the time that requests run at. Move it to test what expires. `bootWith` starts an application with
settings made by the test, and a `:memory:` database gets its tables by itself. See
[`starter/src/tests.silk`](../starter/src/tests.silk).
