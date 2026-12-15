# JOSPAN Name Plate Maker

A one-page web app: people type a name, pick a font and colors, preview the plate in 3D, then either **download the STL** or **send it to JOSPAN for printing**.

- `index.html`: the whole site (fonts and code built in, no build step)
- `apps-script/Code.gs`: the order backend. It runs in your Google account, saves orders to a private Drive folder, and notifies you.

Order files are named **`Name - Base color - Top color.stl`**:

| Style | Base (bottom layers) | Top (after the filament change) |
|---|---|---|
| Raised | plate color | letter color |
| Engraved | letter color | plate color |

The filament change height (1 mm by default) is in the order email.

---

## 1. Set up the order backend (about 10 minutes)

1. **Make a private folder.** In Google Drive, create a folder such as `JOSPAN print orders`. Don't share it. Open it and copy the ID from the address bar (the part after `/folders/`).
2. **Make the script.** Go to [script.google.com](https://script.google.com) and click **New project**. Delete the sample code, then paste in `apps-script/Code.gs`. Fill in the `SETTINGS` block at the top:
   - `FOLDER_ID`: the ID from step 1
   - `NOTIFY_EMAIL`: where order emails should go
   - `NTFY_TOPIC` *(optional)*: sends a push notification to your phone (see section 3)
3. **Authorize it.** Pick `setupCheck` in the function dropdown and click **Run**. Approve the permissions; Google warns because it's your own unverified script. You should get a "setup OK" email.
4. **Deploy it.** Click **Deploy → New deployment**, set the type to **Web app**, and choose:
   - Execute as: **Me**
   - Who has access: **Anyone**

   Click **Deploy** and copy the **Web app URL** (it ends in `/exec`). Open that URL in a browser and you should see `{"ok":true,...}`.

> When you change the script later, use **Deploy → Manage deployments → ✏️ → Version: New version**. That keeps the same URL. A "New deployment" gives you a new URL.

## 2. Publish the site on GitHub Pages with your subdomain

1. Open `index.html` and find the **SITE SETTINGS** block near the top. Paste your `/exec` URL into `endpoint: ''`. You can also edit `COLORS` there to match the filament you stock. If you change color names, update `COLORS` in `Code.gs` too, because the backend rejects names it doesn't know.
2. Create a new GitHub repo (for example `nameplate`) and upload `index.html`, `bulk-order.html`, `filament.json` and `README.md` to the root of the repo (GitHub Pages serves `bulk-order.html` at both `/bulk-order.html` and `/bulk-order`). Both pages have their own SITE SETTINGS block, so paste the endpoint into both. `maxBulkItems` in the page should match `MAX_BULK_ITEMS` in `Code.gs`.
   **Don't commit your filled-in `Code.gs`.** It would publish your email address and folder ID, and a Turnstile secret if you add one.
3. In the repo, go to **Settings → Pages**. Under Source, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. **Subdomain:** at your DNS provider, add a **CNAME** record for the name you want (for example `plates`) pointing to `YOUR-GITHUB-USERNAME.github.io`. Then in **Settings → Pages → Custom domain**, enter `plates.yourdomain.com` and save. Once the DNS check passes, tick **Enforce HTTPS**.
5. Recommended: verify the domain under **GitHub → Settings (your account) → Pages → Verified domains**. That stops anyone else from claiming your subdomain if the repo is ever removed.

## Filament stock (filament.json)

`filament.json` in the repo is your stock list. Both pages read it every time they open, and `Code.gs` checks every order against it.

```json
{
  "PETG": {
    "Orange": { "hex": "#FF854D", "inStock": true },
    "Green":  { "hex": "#38AF69", "inStock": false }
  },
  "Silk PLA": {
    "Gold":   { "hex": "#D4A017", "inStock": true }
  }
}
```

- **Out of stock:** change `true` to `false` and commit (the pencil icon on github.com or in the GitHub app). The site updates once Pages finishes deploying, usually within a minute or two.
- **New color or material:** copy a line or a whole block. The names show up in the picker and in file titles (`Name - Material - Base - Top`). `hex` is only the preview color.
- Keys starting with `_` (like `"_note"`) are ignored, so you can leave notes in the file.
- Customers pick one material per plate. Out-of-stock colors show crossed out (set `hideOutOfStock: true` in the pages' SITE SETTINGS to hide them instead). A material with nothing in stock is greyed out.
- If a color sells out while it's in someone's bulk cart, the review screen marks that plate in red and won't send until they pick another color.
- **Typos are safe:** if the file can't be read (a missing comma, say), the pages keep the built-in COLORS list and the backend keeps the last good copy it read. Paste the file into jsonlint.com if you're unsure.
- In `Code.gs`, set `INVENTORY_URL` to the file's address on your site, e.g. `https://plates.yourdomain.com/filament.json`. The backend re-reads it at most every 2 minutes. To see what it's using right now, open your `/exec` URL with `?inventory` on the end; `?inventory&refresh` makes it re-read the file immediately.

## Bulk orders

Customers design a plate, press **Add to cart**, and repeat. The cart is kept in their browser, so it survives a reload (plates made with an uploaded custom font can't be rebuilt after a reload and must be re-added). **Review order** shows a thumbnail, name, size, style, colors, font and a quantity stepper for each plate. Sending creates one subfolder in your Drive folder, `Bulk <ref> - <customer>`, holding the numbered model files (`01 - Name - base - top.stl` or `.3mf`), a preview JPG of each, and `Order summary.txt`. You get one email for the whole order. If the connection drops partway, pressing Send again resumes; plates already uploaded aren't duplicated.

## 3. Phone notifications (optional)

Install the free **ntfy** app (Android/iOS) and subscribe to a topic name that is hard to guess, such as `jospan-orders-7f3k2q`. Put the same name in `NTFY_TOPIC`. Each order then pushes "Rebekah - Navy - White x2 from Customer" to your phone.

ntfy topics are public to anyone who knows the name, so pick a random one. The push includes the plate title and the customer's first name, but not their contact details.

## 4. Spam protection

These are built in:
- a hidden honeypot field
- strict checks on every request: valid STL, known colors, color layers matching the chosen style, quantity limit, length limits
- an hourly cap (`MAX_PER_HOUR`)
- the Drive folder is never shared

If you start getting junk, add **Cloudflare Turnstile** (free):
1. Create a widget at dash.cloudflare.com → Turnstile, with your subdomain as the hostname.
2. Put the **site key** in `turnstileSiteKey` in `index.html`.
3. Put the **secret key** in `TURNSTILE_SECRET` in `Code.gs`, then deploy a new version.

**Limits:** a personal Google account can send about 100 emails a day through Apps Script. That's plenty for orders, and it's another reason the hourly cap exists.

## How it works

The browser does all the 3D work: font outlines become a watertight solid, then a binary STL. Nothing is uploaded unless the customer presses **Send it**. When they do, the STL and order details go to your Apps Script, which checks them, saves `Name - Base - Top.stl` to your folder (order details go in the file's Drive description), and emails you a link.
