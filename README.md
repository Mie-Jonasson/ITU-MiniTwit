Repository for Project work in DevOps course @ ITU (KSDSESM1KU)

# MiniTwit — High-Level Overview

A small Flask + SQLite microblogging app: users register, post messages, follow each other, and view timelines.

## Architecture

```mermaid
flowchart TB
    subgraph Client
        Browser
    end
    subgraph MiniTwit["MiniTwit (Flask)"]
        minitwit["minitwit.py: routes + DB helpers"]
    end
    subgraph Data
        SQLite[(schema.sql: user, message, follower)]
    end
    subgraph UI
        templates["Jinja2 templates: layout, login, register, timeline"]
        static["style.css"]
    end
    subgraph Ops
        control["control.sh: init / start / stop"]
        flag_tool["flag_tool: inspect / flag tweets"]
    end
    Browser --> minitwit
    minitwit --> templates
    minitwit --> static
    minitwit --> SQLite
    control --> minitwit
    flag_tool --> SQLite
```

## Files at a Glance

| File | Purpose |
|------|--------|
| **minitwit.py** | Flask app: config, DB connection, all routes (timeline, login, follow, etc.) |
| **schema.sql** | DB schema: `user`, `message`, `follower` tables |
| **templates/** | Jinja2 HTML: `layout.html` (base), `login.html`, `register.html`, `timeline.html` |
| **static/style.css** | Page styling |
| **minitwit_tests.py** | Unittest suite (register, login, messages, timelines) |
| **control.sh** | Script: `init` DB, `start`/`stop` app, `inspectdb`/`flag` via flag_tool |
| **flag_tool** / **flag_tool.c** | CLI: list tweets (`-i`), flag tweets by ID |
| **Makefile** | `make init` (DB), `make build` (flag_tool), `make clean` (flag_tool) |

## Key Functions (for developers)

**minitwit.py**
- `connect_db()`, `init_db()`, `query_db()` — DB access
- `get_user_id()`, `format_datetime()`, `gravatar_url()` — helpers
- `before_request()` / `after_request()` — DB lifecycle
- Routes: `timeline`, `public_timeline`, `user_timeline`, `follow_user`, `unfollow_user`, `add_message`, `login`, `register`, `logout`

**minitwit_tests.py**
- Helpers: `register()`, `login()`, `logout()`, `add_message()`, `register_and_login()`
- Tests: `test_register`, `test_login_logout`, `test_message_recording`, `test_timelines`

**flag_tool.c**
- `main()` — `-h` help, `-i` dump messages, or flag by `message_id`
