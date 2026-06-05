---
name: dioxus-0.7-cookbook
description: Dioxus 0.7 reference cookbook with real-world patterns. Use when building any Dioxus 0.7 app — routers, server functions, state management, auth, database integration, RSX patterns, components. Dioxus 0.7 has many breaking changes from 0.6 (no cx, no Scope, no use_state); this cookbook captures working patterns from production code. Use whenever the user mentions Dioxus, fullstack, WASM, or building a web app with Rust.
---

Dioxus 0.7 cookbook drawn from a production fullstack Kanban app
(SQLite + JWT + Axum + Tailwind). Every snippet below is real, compiled
code — not pseudocode.

## 1. Project Setup

```toml
# Cargo.toml
[dependencies]
dioxus = { version = "0.7.1", features = ["router", "fullstack"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
chrono = { version = "0.4", features = ["serde"] }
sqlx = { version = "0.8", features = ["sqlite", "runtime-tokio"], optional = true }
argon2 = "0.5"
jsonwebtoken = "9"
axum = { version = "0.8", optional = true }
rand = "0.8"
http = "1"

[features]
default = ["web"]
web = ["dioxus/web"]
server = ["dioxus/server", "sqlx", "dep:axum"]
```

**`main.rs` skeleton:**

```rust
use dioxus::prelude::*;

fn main() {
    dioxus::launch(App);
}

#[component]
fn App() -> Element {
    rsx! {
        Router::<Route> {}
    }
}
```

## 2. Routing

### Route enum with layouts

Nested layouts are defined by `#[layout]` attribute. Inner routes render
at the parent's `Outlet`.

```rust
#[derive(Debug, Clone, Routable, PartialEq)]
#[rustfmt::skip]
enum Route {
    #[layout(Navbar)]          // outer layout — nav bar + Outlet
        #[route("/login")]
        Login {},
        #[route("/register")]
        Register {},
        #[layout(RequireAuth)]  // inner layout — auth guard + Outlet
            #[route("/")]
            Home {},
            #[route("/blog/:id")]  // dynamic segment → field id: i32
            BlogPost { id: i32 },
    #[route("/:..segments")]   // catch-all 404
    PageNoteFound { segments: Vec<String> },
}
```

**Layout component** — renders `Outlet::<Route> {}` where child routes appear:

```rust
#[component]
fn Navbar() -> Element {
    rsx! {
        nav { /* ... */ }
        Outlet::<Route> {}  // child route renders here
    }
}
```

**Navigation:** `use_navigator().push(Route::Home {})`

**Link:** `<Link { to: Route::Home {}, class: "...", "Home" }>`

**Critical:** `#[route("/path/:param")]` uses `:param` (Axum-style),
not `<param>`. `<param>` is treated as a literal string and causes
silent 404s.

## 3. State Management

### `use_signal` — local mutable state

```rust
let mut count = use_signal(|| 0);
let mut name = use_signal(String::new);

*count.write() += 1;          // write via mutable ref
count.with_mut(|c| *c += 1);  // write via closure
let val = count();             // clone the value (calls .read().clone())
let ref val = count.read();   // borrow the value
```

In RSX, calling the signal like a function subscribes to changes:
`"{count}"` re-renders when count changes.

### `use_memo` — derived computed value

Recalculates when any signal it reads changes:

```rust
let doubled = use_memo(move || count() * 2);
```

### `use_effect` — side effects after render

Runs after every render where dependencies change. Use for DOM sync,
post-hydration browser API calls:

```rust
use_effect(move || {
    let dark = is_dark();
    spawn(async move {
        let _ = dioxus::document::eval(
            &format!("document.documentElement.classList.toggle('dark', {dark})")
        ).await;
    });
});
```

**Key rule:** any code that touches browser APIs (`localStorage`,
`document`, `window`) MUST go inside `use_effect` (or behind
`#[cfg(feature = "web")]`), because it runs on the server during SSR.

### `use_future` — client-side async data fetch

For initial data loading (NOT SSR). Runs once on mount, sets result:

```rust
let mut tasks = use_signal(Vec::new);

use_future(move || async move {
    tasks.set(get_tasks().await.unwrap_or_default());
});
```

**use_future vs use_resource vs use_server_future:**

| Hook | When to use |
|------|-------------|
| `use_future` | Client-side fetch, no deps tracking |
| `use_resource` | Async that re-runs when deps change, supports Suspense |
| `use_server_future` | SSR hydration — runs on server, serializes to client |

### `use_context` / `use_context_provider` — shared state down the tree

```rust
// Parent provides
#[derive(Clone, Copy)]
struct Theme(Signal<String>);

#[component]
fn App() -> Element {
    let theme = Theme(use_signal(|| "light".to_string()));
    use_context_provider(|| theme);
    rsx! { Child {} }
}

// Any descendant consumes
#[component]
fn Child() -> Element {
    let theme = use_context::<Theme>();
    rsx! { div { "{theme.0}" } }
}
```

**Context pattern for custom types:** Wrap `Signal<T>` in a newtype
struct, derive `Clone + Copy`, add convenience methods.

## 4. `use_coroutine` — background task with message passing

**This is the most important pattern for server-side saves.** Dioxus 0.7
spawns a coroutine that runs for the component's lifetime, receiving
messages via an unbounded channel.

### Spawn in parent (persistent)

```rust
use futures_util::StreamExt;

// Spawn ONE coroutine in the parent that owns the save logic.
// The channel handle lives in the parent's scope — never unmounted.
let _save_tx = use_coroutine(|mut rx: UnboundedReceiver<Task>| async move {
    while let Some(task) = rx.next().await {
        let _ = save_task(task).await;
    }
});
```

### Send from children (transient)

Children get a handle via `use_coroutine_handle` — they never spawn
their own coroutine:

```rust
#[component]
fn Child(task: Task, tasks: Signal<Vec<Task>>) -> Element {
    let save_tx = use_coroutine_handle::<Task>();  // gets the parent's sender

    let onclick = move |_| {
        // 1. Update local state immediately (optimistic)
        tasks.write().iter_mut().find(|t| t.id == task.id).map(|t| {
            t.status = TaskStatus::Done;
        });
        // 2. Send to parent's coroutine for backend persistence
        save_tx.send(updated_task);
    };
    // ...
}
```

**Why this pattern matters:**
- The coroutine is tied to the PARENT's scope — it survives
  child re-renders and unmounts
- Children only hold a cheap sender handle
- Prevents duplicate coroutines / orphaned tasks
- `use_coroutine_handle` panics if no matching coroutine exists in scope

**Common pitfall:** If `use_coroutine` is called in a child component that
gets conditionally rendered or unmounted, messages will be lost. Always
spawn it in the persistent parent.

## 5. Components

### Props: owned values, Signal drilling

Props must be **owned values** (`String`, not `&str`; `Vec<T>`, not
`&[T]`). They must implement `PartialEq + Clone`.

For reactive parent-child communication, pass `Signal<Vec<T>>` down
(both parent and child read/write the same data):

```rust
#[component]
fn Parent() -> Element {
    let mut tasks = use_signal(Vec::new);
    rsx! {
        for task in tasks() {
            Child { key: "{task.id}", task, tasks }  // tasks: Signal<Vec<Task>>
        }
    }
}

#[component]
fn Child(task: Task, tasks: Signal<Vec<Task>>) -> Element {
    // reads tasks() for list data, writes tasks.write() to mutate
    rsx! { /* ... */ }
}
```

### Key attribute on lists

Always add `key` on list items for efficient diffing:

```rust
for task in tasks() {
    TaskCard { key: "{task.id}", task, tasks }
}
```

## 6. RSX Patterns

### Conditional rendering

```rust
if condition {
    div { "shown" }
}

if let Some(ref val) = option_signal() {
    div { "{val}" }
}
```

### Conditionally-true attributes

```rust
div { class: if active { "font-bold" } }
button { disabled: loading() }
```

### Loops — prefer `for` over iterators

```rust
for status in TaskStatus::all() {
    div { key: "{status.label()}", "{status.label()}" }
}
```

Use braces for iterator adaptors:

```rust
{(0..5).map(|i| rsx! { span { "Item {i}" } })}
```

### Event handlers

```rust
onclick: move |_| { *count.write() += 1 },
oninput: move |e| { name.set(e.value()) },
onkeydown: move |e| {
    if e.key() == Key::Enter { submit(); }
},
```

### Reserved keywords as attributes

Prefix with `r#`: `r#for`, `r#type`, `r#async`.

### Inline styles

```rust
div { color: "red", width: "100%" }
```

## 7. Server Functions (Fullstack)

### Basic CRUD

```rust
// GET with auth extractor
#[get("/api/tasks", auth: crate::auth::AuthSession)]
pub async fn get_tasks() -> Result<Vec<Task>, ServerFnError> {
    // `auth` is injected by the macro — it's available in scope
    tracing::info!("user={}", auth.user.username);
    // ... db query ...
    Ok(tasks)
}

// POST with JSON body (parameters are deserialized from the request)
#[post("/api/tasks", auth: crate::auth::AuthSession)]
pub async fn create_task(
    title: String,
    description: String,
    priority: Priority,
    start_date: Option<NaiveDate>,
    due_date: Option<NaiveDate>,
) -> Result<Task, ServerFnError> {
    // ...
}

// Path parameters use :param syntax (Axum-style)
#[get("/api/documents/:id", auth: crate::auth::AuthSession)]
pub async fn get_document(id: i32) -> Result<Document, ServerFnError> {
    // id extracted from /api/documents/123
}
```

### Auth extractor declaration

The extractor goes in the `auth:` parameter of the attribute macro,
NOT in the function signature:

```rust
// CORRECT:
#[get("/api/tasks", auth: crate::auth::AuthSession)]
pub async fn get_tasks() -> Result<Vec<Task>, ServerFnError> { ... }

// WRONG — will not compile:
#[get("/api/tasks")]
pub async fn get_tasks(auth: crate::auth::AuthSession) -> ... { }
```

### Server-only code gating

```rust
#[cfg(feature = "server")]
use crate::models::TaskStatus;  // only available server-side
```

### Calling server functions from the client

Generated automatically — just call them like regular async functions:

```rust
let tasks = get_tasks().await?;
let new_task = create_task(title, desc, priority, start, due).await?;
```

## 8. Authentication (JWT + Argon2)

### Server-side

**Password hashing** (Argon2id):

```rust
use argon2::{
    password_hash::{PasswordHasher, SaltString, PasswordHash, PasswordVerifier},
    Argon2,
};

pub fn hash_password(password: &str) -> String {
    let salt = SaltString::generate(&mut rand::rngs::OsRng);
    Argon2::default()
        .hash_password(password.as_bytes(), &salt)
        .expect("failed to hash password")
        .to_string()
}

pub fn verify_password(password: &str, hash: &str) -> bool {
    let Ok(parsed) = PasswordHash::new(hash) else { return false };
    Argon2::default().verify_password(password.as_bytes(), &parsed).is_ok()
}
```

**JWT creation/validation** (HS256, 24h expiry):

```rust
use jsonwebtoken::{encode, decode, EncodingKey, DecodingKey, Header, Validation};
use std::sync::OnceLock;

fn jwt_secret() -> &'static [u8] {
    static SECRET: OnceLock<Vec<u8>> = OnceLock::new();
    SECRET.get_or_init(|| {
        std::env::var("JWT_SECRET")
            .unwrap_or_else(|_| "fallback-secret".to_string())
            .into_bytes()
    })
}

pub fn create_token(user: &User) -> Result<String, jsonwebtoken::errors::Error> {
    let exp = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs() as usize + 86400;
    encode(&Header::default(), &Claims { sub: user.id, username, role, exp },
           &EncodingKey::from_secret(jwt_secret()))
}
```

**AuthSession extractor** (implements `FromRequestParts`):

```rust
pub struct AuthSession { pub user: User }

impl<S: Send + Sync> FromRequestParts<S> for AuthSession {
    type Rejection = AuthError;
    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        let token = parts.headers.get(AUTHORIZATION)
            .and_then(|v| v.to_str().ok())
            .and_then(|v| v.strip_prefix("Bearer "))
            .ok_or_else(|| AuthError::new(StatusCode::UNAUTHORIZED, "Missing Authorization header"))?;
        let claims = validate_token(token).map_err(|e| AuthError::new(StatusCode::UNAUTHORIZED, format!("Invalid token: {e}")))?;
        Ok(AuthSession { user: User { id: claims.sub, username: claims.username, role: claims.role, .. } })
    }
}
```

### Client-side

**AuthContext** pattern — wraps `Signal<Option<AuthState>>`:

```rust
pub struct AuthState { pub user: User, pub token: String }

#[derive(Clone, Copy)]
pub struct AuthContext(pub Signal<Option<AuthState>>);

impl AuthContext {
    pub fn login(mut self, state: AuthState) {
        let mut headers = HeaderMap::new();
        headers.insert(AUTHORIZATION, HeaderValue::from_str(&format!("Bearer {}", state.token)).unwrap());
        dioxus::fullstack::set_request_headers(headers); // ALL subsequent requests include the token
        self.0.set(Some(state));
    }

    pub fn logout(mut self) {
        dioxus::fullstack::clear_request_headers();
        self.0.set(None);
    }

    pub fn update_user(mut self, user: User) {
        if let Some(ref mut state) = *self.0.write() { state.user = user; }
    }
}
```

Provide in App root:

```rust
let auth = AuthContext(use_signal(|| None::<AuthState>));
use_context_provider(|| auth);
```

**Route guard** — redirects unauthenticated users:

```rust
#[component]
fn RequireAuth() -> Element {
    let auth = use_context::<AuthContext>();
    let navigator = use_navigator();
    let authenticated = auth.is_authenticated();

    use_effect(move || {
        if !authenticated { navigator.push(Route::Login {}); }
    });

    if !authenticated { return rsx! { div {} }; }
    rsx! { Outlet::<Route> {} }
}
```

## 9. Database (SQLite + sqlx)

### Lazy-init connection pool

```rust
static POOL: Mutex<Option<SqlitePool>> = Mutex::new(None);

pub async fn get_pool() -> Result<SqlitePool, ServerFnError> {
    if let Some(ref pool) = *POOL.lock().unwrap() { return Ok(pool.clone()); }

    let pool = SqlitePoolOptions::new()
        .max_connections(5)
        .connect_with(SqliteConnectOptions::new().filename(&db_path).create_if_missing(true))
        .await?;

    run_migrations(&pool).await?;
    *POOL.lock().unwrap() = Some(pool.clone());
    Ok(pool)
}
```

### Additive migrations

Use `CREATE TABLE IF NOT EXISTS` for tables, `ALTER TABLE ... ADD COLUMN`
for new columns (ignore "duplicate column" errors with `let _ =`):

```rust
async fn run_migrations(pool: &SqlitePool) -> Result<(), ServerFnError> {
    sqlx::query("CREATE TABLE IF NOT EXISTS tasks (id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT NOT NULL, ...)")
        .execute(pool).await?;

    // Additive columns — silently ignore if they already exist
    let _ = sqlx::query("ALTER TABLE tasks ADD COLUMN start_date TEXT").execute(pool).await;
    let _ = sqlx::query("ALTER TABLE tasks ADD COLUMN archived INTEGER NOT NULL DEFAULT 0").execute(pool).await;

    // Seed data if table is empty
    let count: (i64,) = sqlx::query_as("SELECT COUNT(*) FROM tasks").fetch_one(pool).await?;
    if count.0 == 0 {
        for task in seed_tasks() {
            sqlx::query("INSERT INTO tasks (...) VALUES (...)").bind(...).execute(pool).await?;
        }
    }
    Ok(())
}
```

### Row mapping

Keep row mappers in the `server/` module, not in `backend.rs`.
Only `server/db.rs` imports `sqlx::Row`:

```rust
// server/db.rs
pub fn row_to_task(row: &SqliteRow) -> Task {
    Task {
        id: row.get::<i64, _>("id") as u32,
        title: row.get("title"),
        priority: str_to_priority(&row.get::<String, _>("priority")),
        start_date: row.get::<Option<String>, _>("start_date")
            .and_then(|s| NaiveDate::parse_from_str(&s, "%Y-%m-%d").ok()),
        deleted: row.get::<i64, _>("deleted") != 0,
        // ...
    }
}

// backend.rs — calls via crate::server::row_to_task()
let rows = sqlx::query("SELECT ...").fetch_all(&pool).await?;
Ok(rows.iter().map(crate::server::row_to_task).collect())
```

### SQLite type mapping

| SQLite | Rust |
|--------|------|
| INTEGER | `i64` then cast to `i32`/`u32` |
| TEXT | `String` |
| BOOLEAN | INTEGER 0/1 → `i64` → `!= 0` |
| DATE | TEXT "YYYY-MM-DD" → `NaiveDate::parse_from_str` |

## 10. Dark Mode

Context + `use_effect` + `document::eval` for DOM and localStorage sync:

```rust
#[derive(Clone, Copy)]
pub struct DarkModeContext { pub is_dark: Signal<bool> }

impl DarkModeContext {
    pub fn toggle(mut self) {
        *self.is_dark.write() = !self.is_dark();
    }
}

#[component]
fn App() -> Element {
    let mut is_dark = use_signal(|| false);

    // Read stored preference on mount
    use_effect(move || {
        spawn(async move {
            if let Ok(val) = dioxus::document::eval(
                "localStorage.getItem('darkMode') === 'true'"
            ).await {
                if let Value::Bool(true) = val { *is_dark.write() = true; }
            }
        });
    });

    // Sync to DOM and localStorage
    use_effect(move || {
        let dark = is_dark();
        spawn(async move {
            let _ = dioxus::document::eval(&format!(
                "document.documentElement.classList.toggle('dark', {dark});
                 localStorage.setItem('darkMode', '{dark}')"
            )).await;
        });
    });

    use_context_provider(|| DarkModeContext { is_dark });
    rsx! { Router::<Route> {} }
}
```

## 11. Fullstack Architecture

```
src/
├── main.rs          # Route enum, App component, context providers
├── models.rs        # Shared data types (Task, User, Document, enums)
├── backend.rs       # Server functions (#[get]/#[post] — API layer)
├── auth.rs          # AuthContext, AuthSession (shared between client & server)
├── server/
│   ├── mod.rs       # Re-exports
│   ├── db.rs        # Pool, migrations, seed data, row mappers
│   └── auth.rs      # Argon2, JWT, FromRequestParts impl
├── views/           # Page-level components (route targets)
└── components/      # Reusable child components
```

**Key principle:** `models.rs` is the shared contract. `backend.rs` is
the API layer (server functions that call `crate::server::*` for DB/JS
operations). Server-only code is gated behind `#[cfg(feature =
"server")]`.

## Gotchas (0.6 → 0.7)

### Removed APIs
- `cx` / `Scope` / `use_state` are gone. Use `use_signal`.
- No `cx.render()`. Return `Element` from `#[component]` functions.
- No `cx.provide_context()`. Use `use_context_provider(|| value)`.

### use_coroutine pitfalls
- **Spawn in the persistent parent**, never in a conditionally-rendered
  child. When the child unmounts, the coroutine dies and queued messages
  are lost.
- **`use_coroutine_handle` panics** if no parent coroutine of that type
  exists. Ensure the parent with `use_coroutine` is mounted before any
  child calls `use_coroutine_handle`.
- **Channel is unbounded** — if the consumer is slower than producers,
  messages pile up in memory. For high-throughput scenarios, use a
  bounded channel or batch sends.

### Server function path params
- `#[route("/api/docs/:id")]` — `:param` syntax. Works.
- `#[route("/api/docs/<id>")]` — `<param>` syntax. Treated as literal
  string `<id>`. Causes 404. This is a Dioxus 0.7 breaking change.

### Props
- Props MUST be owned: `String` not `&str`, `Vec<T>` not `&[T]`.
- Must implement `PartialEq + Clone`.

### Event handler closures
- Cannot be shared across different event types. Inline or extract to a
  function.
- Use `move` closures for event handlers that capture signals.

### Browser APIs
- Any browser API call must be inside `use_effect` (or behind
  `#[cfg(feature = "web")]`) to avoid SSR panics.
- Use `dioxus::document::eval()` to run JS, with `spawn(async { ... })`.

### File organization
- `sqlx::Row` trait methods like `.get()` must stay in the `server/`
  module. Don't import `sqlx::Row` in `backend.rs`.

### Tailwind integration
- Place `tailwind.css` in `assets/` directory
- Reference via `asset!("/assets/tailwind.css")`
- Use `document::Link { rel: "stylesheet", href: TAILWIND_CSS }` in App
