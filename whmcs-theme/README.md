
## Logo + tagline (23 Dec 2026)
- Logo files are served from cresorahost.com: /cresora-logo.png (black text, for emails/invoices) and /cresora-logo-white.png (white text, client area header via custom.css). Copies in this folder.
- header.tpl: added `<span class="cr-tagline d-none d-sm-inline-block">Design with purpose!</span>` right after the `navbar-brand` link; favicon/apple-touch data URIs swapped to favicon-64.png / apple-touch-icon.png.
- To roll back: logo rule previously used https://cresorawebdesign.com/wp-content/uploads/2026/08/cresoraweb-green-white-v5.svg at 130x46; General Settings Logo URL was the same SVG. Remove the cr-tagline span. Old favicon is in git history (whmcs-theme/favicon-64.png before this commit).
