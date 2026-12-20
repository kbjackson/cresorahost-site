# Cresora WebHosting

Source for the Cresora WebHosting sales site and the WHMCS Cloud client area theme.

## Layout

| Path | What it is | Where it runs |
| --- | --- | --- |
| `site/index.html` | Sales page: domain search, hosting plans, client login links | https://cresorahost.com (xCloud static site on A10VPS-03, 2.25.128.13) |
| `whmcs-theme/custom.css` | Client area styles, child of WHMCS `twenty-one` | WHMCS Cloud Theme Editor, client area at https://portal.cresorahost.com |
| `design/` | Homepage mockup and the Cresora mark used in it | Reference only |

## Deploying changes

- **Sales site:** in xCloud, open the cresorahost.com site and replace `index.html` (File Manager, or Site Settings > files). The page is static; PHP is off.
- **Client area:** in WHMCS Cloud admin, Addons > Theme Editor, open the Cresora theme and paste `custom.css`. Cloud does not accept theme uploads, so the Theme Editor is the only way in.

## Brand

Cresora Web Design brand until a hosting logo exists: ground `#0A0A09`, lime `#9EDB1A` (buttons use dark text `#13200D`), Urbanist. On white, links use `#3F7D0A` because lime fails contrast there.

## Links to the client area

All order, domain and login links point to `https://portal.cresorahost.com/...` (WHMCS Cloud). Product links use the store slugs from WHMCS, for example `index.php?rp=/store//business-cloud-hosting`.

## Client area favicon
The Theme Editor blocks external URLs in .tpl files, so `whmcs-theme/favicon-64.png` is embedded as a base64 data URI in the Cresora theme's `header.tpl`, just before `</head>` (link tags with id `cresora-favicon` and an apple-touch-icon).
