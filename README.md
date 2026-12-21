# AIES Customer App: developer hand-off

The design hand-off for the AIES customer web app. Open `index.html` in a browser; everything works offline.

| Folder | What's in it |
|---|---|
| `design-system/` | The component library. Tokens (colours, spacing, type, radius, shadows) as CSS variables, plus one page per component with its exact HTML, options and behaviour. Start at `design-system/index.html`. |
| `signup-flow/` | The page code for the new sign-up flow: log in page, sign-up steps 1–4, "Create your first shipment" and the new-customer dashboard. `signup-flow/index.html` lists every screen and state, with a link to open each one. |

More modules (Dashboard, Create shipment, Shipments) will get their own folder next to `signup-flow/`.

All data in these files is dummy.
