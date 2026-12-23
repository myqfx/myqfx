# MyQFX site (GitHub Pages)

## Pages
- `index.html`  = home page (aager user.html)
- `cmo.html`    = CMO page
- `administration.html`  = admin panel (nav bar-e link nai, shudhu URL jante hobe)
- `legal-*.html` = footer pages
- `images/`     = sob image (logo, ID card, certificates, payment logos)

## Upload korar age 4ta jinis fill koro
1. `index.html`, `administration.html`, `cmo.html` -- tinta file-e `API_URL` khuje Apps Script `/exec` URL boshao.
2. `Code.gs` (Apps Script editor-e) -- `SITE_BASE_URL` e GitHub Pages address boshao, jemon `https://USERNAME.github.io/REPO` (shesh-e `/` hobe na).
3. Apps Script-e Deploy -> Manage deployments -> Edit -> New version -> Deploy.
4. Wallet address `index.html` ar `cmo.html`-e already ache. Ekbar check kore nao.

## GitHub-e upload (phone theke)
1. github.com -> New repository (Public) -> Create.
2. Add file -> Upload files -> sob `.html` file select kore Commit.
3. `images` folder: Add file -> Create new file -> naam-e `images/readme.txt` lekho, kichu text dao, Commit.
4. Ekhon `images` folder-e dhuko -> Add file -> Upload files -> 7ta image select kore Commit.
5. Settings -> Pages -> Source: Deploy from a branch -> main / (root) -> Save.
6. 1-2 minute por site: `https://USERNAME.github.io/REPO/`

## Gurutwopurno
- `Code.gs` GitHub-e upload korbe NA. Eta shudhu Apps Script editor-e thakbe (ta-te Sheet ID ache).
- Repo Public hole `API_URL` ar wallet address sobai dekhte pabe.
