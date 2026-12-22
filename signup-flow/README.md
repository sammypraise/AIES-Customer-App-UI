# New sign-up flow: page code

The code for every screen in the new sign-up journey:

1. Log in page, with "Sign up" and "Quick registration".
2. Sign-up steps: Start, Enter your code, Your details, You're all set.
3. The full-page "Create your first shipment" flow.
4. The new-customer dashboard.

**Start with `index.html`.** It lists every screen and state from the dev canvas (70 of them). Each row gives:

- its source file;
- the settings that put the page in that state;
- an **Open** link that shows it live.

Desktop and mobile use the same code; the layout responds to the screen width.

## What's in this folder

| Folder | What it is |
|---|---|
| `src/` | The page code. One file per page, holding the markup (template), the page styles and the screen logic: steps, validation, errors and popups. |
| `open/` | The same pages built into standalone HTML files. They open in a browser and work offline. Add the settings from `index.html` to the address to open a given state, for example `open/AIES-CreateShipment-Web.html?focused=true&screen=payment`. |
| Inspect | Add `inspect=1` to any page address in `open/`, or tick "Open pages with Inspect on" in `index.html`, or switch Inspect on in the prototype's toolbar. Hovering anything then shows its size, padding, gap, radius, border, font, size, weight, line height and colours (with token names) in a panel in the top-right corner. Click to pin; Esc turns it off. |
| `open/Whole-flow-prototype.html` | The whole journey as one clickable prototype, with a toolbar for device, mode and Jump to. |
| `assets/` | The images the pages use: logo, mark, DHL and the payment-provider logos. |

## Which file is which

| File | Screens |
|---|---|
| `src/Flow.dc.html` | Log in page. Only the "Don't have an account? Sign up" and "Quick registration" links matter here. |
| `src/Onboarding-New.dc.html` | Sign-up steps 1–4. |
| `src/CreateShipment.dc.html` | Create shipment. The first-shipment flow is `focused="true"`; the file also holds the in-app flow. |
| `src/Dashboard.dc.html` | Dashboard. The new customer is `account="new"`. |

## How to read a source file

- The **markup** is the `<x-dc>` block near the top:
  - `{{name}}` is a value from the logic;
  - `<sc-if>` shows a part only when a condition is true;
  - `<sc-for>` repeats a part for each item in a list.
- The **styles** are in the `<style>` inside `<helmet>`. Colours, spacing and radius use the CSS variables from `../design-system/assets/tokens.css`.
- The **logic** is the `class Component` script at the bottom:
  - `this.state` holds what changes on the screen;
  - `renderVals()` works out what the markup shows;
  - handlers such as `next`, `pick…` and `set…` run when the customer acts;
  - validation messages are written out in full there.
- **Components:** a tag like `<x-import component-from-global-scope="AIES.Input" …>` is a component from our library. Each one has a page under `../design-system/components/` with its HTML, options and behaviour, for example `../design-system/components/Input.html`. Every component is an Ant Design component with our tokens, so in Angular they map to ng-zorro (`Input` → `nz-input`, `Select` → `nz-select`, `Modal` → `nz-modal`, `Steps` → `nz-steps`, and so on).
- The `demo` setting only exists to show error and popup states on the canvas. In the app, those states come from real validation and API responses.

## Good to know

- This is design reference code, not Angular. Rebuild each page in the app with ng-zorro, the app's own services and our tokens. Copy the copy (labels, messages, errors) exactly as written here.
- All data is dummy, including names, addresses, prices, the unit number `AIES-000001` and the default password `Aies@4821`.
- The source files need our canvas runtime to render, so use the files in `open/` to see them working. GitHub shows HTML as code: clone the repo or download it, then open `index.html` in a browser.
- This folder is rebuilt whenever a sign-up screen changes. Check the commit history to see what changed.
