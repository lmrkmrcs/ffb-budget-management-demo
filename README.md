# FFB Collecting Budget Management System: case study

A self-hosted budget tracking system for palm oil **FFB collecting centres**, built during my software developer internship at a palm oil mill in Sabah, Malaysia (March – August 2026). Used to plan and monitor operating budgets across multiple sites and financial years.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tkinter](https://img.shields.io/badge/Tkinter-FF6F00?style=flat-square)
![stdlib only](https://img.shields.io/badge/server-stdlib_only-success?style=flat-square)

> ### 📋 About this repository
> This is a **written case study**, not a code drop. The full source belongs to my employer and is not published here, what follows is the problem, the design decisions, and short excerpts illustrating the techniques used.
>
> All figures in the screenshots are **synthetic**. No real company budget data, site names or staff names appear anywhere in this repository.

---

## The problem

The mill planned its collecting-centre budgets in Excel workbooks that were emailed around and edited by several people. Versions diverged, totals were recalculated by hand, and comparing a site's spending against the previous financial year meant opening two files side by side.

There was also a hard constraint: **office computers had no admin rights.** Nothing could be *installed*, no database server, no Node, no `pip install` of a web framework. Whatever I built had to run from a folder someone could copy onto a shared PC.

## Screenshots

![Dashboard](screenshots/03_dashboard.png)

*The dashboard, rebuilt for a mill manager rather than an analyst. It opens with a plain-language verdict, ranks sites by cost per tonne worst first, splits the one category that dominates spending away from the rest so the smaller bars are readable, and lists changes by ringgit moved rather than by percentage.*

![Budget web interface](screenshots/02_web_ui.png)

*Budget view for one site and financial year, category breakdown with amounts, percentage of total, and inline editing. Labels are bilingual throughout (`SITE / TAPAK`, `FINANCIAL YEAR / TAHUN`, `Estimate / Anggaran`).*

![Cost entry with sub-items](screenshots/05_subitems.png)

*Cost entry. Transport breaks down into sub-items, indented under their parent. The parent keeps its own authoritative figure, and the app reports whether the sub-items reconcile to it instead of silently overwriting it.*

![Settings, sites and per-site categories](screenshots/04_settings.png)

*Settings. Sites are added, renamed and removed here, and each site switches off the cost categories it never uses. Hidden categories stay in the shared list and keep any figures already saved.*

![Settings, cost categories](screenshots/06_categories.png)

*The shared category list, reorderable, with one level of sub-items. New categories can be added as a main line or nested under an existing one.*

![Control panel](screenshots/01_control_panel.png)

*The Tkinter launcher staff actually use: start/stop the server, see both the local and LAN addresses, and a scannable QR code so the manager can open the system on a phone. The IP shown is a placeholder.*

---

## Design decisions

### 1. A web app with no web framework

The deployment constraint drove the whole architecture. A Flask app would have been faster to write and **completely useless**, because nobody could install Flask. So the server is written directly against Python's standard library, `http.server` and `json`, no database:

```python
def do_GET(self):
    parsed = urllib.parse.urlparse(self.path)
    path = parsed.path
    if path in ("/", ""):
        self._respond_html(get_app_html())
    elif path == "/api/shutdown-stream":
        ...
```

Data persists to a single JSON file next to the executable. The whole thing packages into one Windows `.exe` with PyInstaller and runs by double-clicking, no installation, no admin rights, no internet.

### 2. Server-sent events for a clean shutdown

When the operator stops the server from the control panel, open browser tabs need to know. Rather than polling, the server holds an SSE connection open and blocks on a threading event, so shutdown propagates **instantly**, while a keepalive every 25 s stops browsers and proxies from dropping the idle connection:

```python
self.send_header("Content-Type", "text/event-stream")
self.send_header("Cache-Control", "no-cache")
self.send_header("Connection", "keep-alive")
self.end_headers()
_sse_clients.append(self.wfile)

# Wait on the event — wakes up INSTANTLY when shutdown is triggered.
# Keepalive every 25s prevents browser/proxy timeout.
while not _shutdown_event.is_set():
    try:
        self.wfile.write(b": keepalive\n\n")
        self.wfile.flush()
    except:
        break
    _shutdown_event.wait(timeout=25)
```

### 3. Phone access via QR, with a graceful fallback

Once the server runs, **any device on the same WiFi** can reach it, which is what made the system actually get used, since the manager could check budgets from a phone. To remove the friction of typing an IP address, the control panel renders a QR code of the LAN URL.

It uses the `qrcode` library when present, and falls back to a placeholder pattern when it isn't, the fallback is deliberately marked as non-scannable rather than pretending to work:

```python
try:
    import qrcode
    qr = qrcode.QRCode(version=1, box_size=1, border=1,
                       error_correction=qrcode.constants.ERROR_CORRECT_L)
    qr.add_data(text)
    qr.make(fit=True)
    return qr.get_matrix()
except ImportError:
    # Fallback: deterministic pattern from the URL hash.
    # This LOOKS like a QR but won't scan — shown with a note.
```

Either way the matrix is drawn module-by-module onto a Tkinter canvas, so no image files ship with the executable:

```python
def draw_qr_on_canvas(canvas, size, url):
    matrix = generate_qr_matrix(url)
    cell = size / max(len(matrix), len(matrix[0]), 1)
    canvas.create_rectangle(0, 0, size, size, fill="white", outline="")
    for i, row in enumerate(matrix):
        for j, on in enumerate(row):
            if on:
                x1, y1 = j * cell, i * cell
                canvas.create_rectangle(x1, y1, x1 + cell, y1 + cell,
                                        fill="#1a3a2a", outline="")
```

### 4. Bilingual by default, not as an afterthought

Every label exists in both English and Bahasa Malaysia, because office staff worked in Malay while management reporting was in English. Categories carry both forms in the data model rather than in a translation layer:

```python
{"key": "purchase",  "en": "Purchase of FFB",     "ms": "Pembelian FFB"}
{"key": "transport", "en": "FFB Transport Cost",  "ms": "Kos Pengangkutan FFB"}
{"key": "genset",    "en": "Gen Set",             "ms": "Set Penjana"}
```

Reports render in whichever language is selected, so the same system serves both audiences.

### 5. Structure the office can change without calling me

The first version hardcoded everything: three sites, fourteen cost categories, three financial years. That was fine until the mill wanted a fourth collecting centre and a cost line nobody had thought of. Every one of those changes needed a developer, which is a bad place to leave a system you are about to hand over.

Sites and categories are now data, editable from a Settings screen. Categories are a single shared list rather than one list per site, so the dashboard and the reports can still compare sites against each other. Sites that do not use a category switch it off instead:

```python
def _migrate(data):
    """Fill in fields added after v1.0 so older budget_data.json files still load.
    `hidden` is the per-site list of category keys that site doesn't use."""
    for site in data.get("sites", {}).values():
        if not isinstance(site.get("hidden"), list):
            site["hidden"] = []
    return data
```

Switching a category off never deletes anything. Saving merges over the stored costs, so a figure belonging to a hidden category survives untouched rather than being quietly zeroed.

Categories also support one level of sub-items, because the source workbook broke transport down into diesel, road tax, insurance and so on. The parent keeps its own authoritative figure and **never** auto-sums its children. That sounds like the obvious feature to build, and it was the original plan, but the sub-item rows were all still empty while the parent held real money, so a rollup would have wiped the transport figure at every site on first load. The app reports whether the children reconcile and offers a button to roll them up, and leaves the decision to the user.

Because a sub-item is part of its parent's figure, totals count top-level categories only:

```python
def get_total(costs, cats=None):
    """Grand total sums TOP-LEVEL categories only. A sub-item is a breakdown of its
    parent, so counting both would double up. This matches the spreadsheet, where the
    GRAND TOTAL row adds the numbered items and ignores the dashed sub-item rows."""
    child_keys = {c["key"] for c in (cats or []) if c.get("parent")}
    return sum(v for k, v in costs.items()
               if isinstance(v, (int, float)) and k not in child_keys)
```

### 6. A dashboard for a mill manager, not for an analyst

The first dashboard looked good and did its job badly. Reviewing it honestly turned up several problems, and all of them came from designing for someone who reads charts for a living:

- It led with a total, which is just a sum. It never answered the question the page exists to answer.
- The alerts ranked by percentage change, so the top alert was a category that went from RM 615 to RM 30,100. Technically "up 4797%", actually 0.07% of spend. A RM 4.2 million swing elsewhere ranked nowhere.
- Purchase of FFB is around 95% of all spending, so on a shared axis every other bar was an invisible stub.
- One tile counted "active costs". It looked like a metric. No decision ever changed because of it.

The rebuild leads with a sentence in plain language, promotes cost per tonne (the number a mill actually runs on) to first position, ranks sites worst first, splits the dominant category out so the rest are legible, and ranks changes by ringgit moved with anything under RM 5,000 filtered out entirely. It carries about half the content of the old one.

## Feature summary

| Area | What it does |
|---|---|
| **Budgeting** | Per-site budgets across financial years (`2324`, `2425`, `2526`), year-on-year comparison |
| **Categories** | 15 cost lines, FFB purchase & transport, office, quarters, loading ramp, weighbridge, gen set, tools, rental, commission, and more, plus one level of sub-items |
| **Editable structure** | Sites and categories added, renamed, reordered and removed from the app, no code change |
| **Per-site categories** | One shared category list, with each site switching off the lines it never uses |
| **Dashboard** | Plain-language verdict, cost per tonne, sites ranked worst first, changes ranked by ringgit moved |
| **Bilingual** | Full EN / MS labelling throughout UI and reports |
| **Reporting** | Printable HTML reports with configurable signatory blocks for sign-off |
| **Access** | LAN-wide, any PC or phone on the same WiFi, reached via QR code |
| **Deployment** | Tkinter control panel, configurable port, PyInstaller build → click-to-run `.exe` |

## Tech

**Python (stdlib `http.server`, `json`, `threading`) · Tkinter · React · PyInstaller**, around 3,400 lines across server, control panel and front end.

## What I learned

The interesting constraint here wasn't technical complexity, it was **deployment reality**. The best-engineered solution that can't be installed is worth nothing. Writing the server against `http.server` meant it ran anywhere Python did, and packaging it as an `.exe` meant it ran even where Python didn't.

The QR code taught me the same lesson at smaller scale: reach the user where they already are. Staff weren't going to type `http://192.168.x.x:7066` into a phone browser, but they would scan a code.

Rebuilding the dashboard taught me a harder one. My first version was the better looking of the two and the less useful, because I had quietly designed it for someone like me. Ranking alerts by percentage felt rigorous and put a RM 615 line item at the top of a manager's screen while a RM 4.2 million movement sat unmentioned. Being useful to a non-technical user is a design problem, not a decoration problem, and the fix was mostly deleting things.

Making the structure editable taught me the third: hardcoding the shape of the data quietly makes you a permanent dependency. A system nobody but me can extend is not finished, it is just handed over.

## Author

**Leomark Marcus** · [LinkedIn](https://www.linkedin.com/in/leomarkmarcus) · [GitHub](https://github.com/lmrkmrcs)
