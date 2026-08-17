# ProCredit MK — Accounts Prototype

Clickable HTML prototype matching the Figma screens in **SANDBOX — PCB EBA Macedonia** (page `test`, starting node `1722:89852`), using **PCB – EBA Design System – Desktop** tokens (Maison Neue, semantic colors).

## Open

```bash
open index.html
```

Or open `index.html` in any browser.

## Screen URLs (for independent stats)

Each screen writes a unique query string and page title. Analytics tools (Hotjar, Clarity, GA) can therefore split sessions by URL instead of treating the whole prototype as one page.

| Screen | Link |
| --- | --- |
| Accounts · Table (all) | `index.html?screen=accounts-table` |
| Accounts · Table · Current | `index.html?screen=accounts-table&filter=current` |
| Accounts · Table · Saving | `index.html?screen=accounts-table&filter=saving` |
| Accounts · Table · Credit line | `index.html?screen=accounts-table&filter=credit` |
| Accounts · Detailed · Current | `index.html?screen=accounts-detailed&account=acc-current` |
| Accounts · Detailed · Saving | `index.html?screen=accounts-detailed&account=acc-saving` |
| Accounts · Detailed · Credit line | `index.html?screen=accounts-detailed&account=acc-cl` |
| Cards | `index.html?screen=cards` |

The prototype bar shows the current `?screen=…` value and a **Copy screen link** button. Browser Back / Forward also moves between screens.

On each screen change the prototype:

- updates `document.title`
- `history.pushState`s the new URL
- sends a `virtualPageview` to `dataLayer`, plus Hotjar `stateChange` / gtag / Clarity when those scripts are present

## Source

- Table view: [Cards & accounts page](https://www.figma.com/design/H5x4snbNP4lX1ckoCgUULL/-SANDBOX----PCB-EBA-Macedonia?node-id=1722-89852)
- Detailed view: [Cards & accounts page | Accounts](https://www.figma.com/design/H5x4snbNP4lX1ckoCgUULL/-SANDBOX----PCB-EBA-Macedonia?node-id=1722-89767)
- Prototype start: [Figma proto](https://www.figma.com/proto/H5x4snbNP4lX1ckoCgUULL/-SANDBOX----PCB-EBA-Macedonia?node-id=1722-89852&starting-point-node-id=1722%3A89852)

## Flows to try

1. **Table view** — filter chips (All / Current / Saving / Credit line)
2. **Click an account row** → **Detailed view** with that account selected
3. **Table view ↔ Detailed view** toggle in the widget header
4. **Select account cards** in the left pane
5. **Copy account number**
6. Square actions / Show all → toast (handoff out of scope)
7. **Hide balances** (eye icon in header)
8. Sidebar **Accounts** / **Cards** navigation
