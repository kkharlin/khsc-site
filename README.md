# sleep.kharlin.com

Placeholder page of the sleep course: one text, one field, the button «Жду».

- `index.html` – the whole page: CSS, the clouds and the sunset (one WebGL shader), sending. No libraries, no build.
- `privacy.html` – how the contacts are handled.
- Contacts go to `POST https://meqbot.kharlin.com/api/waitlist` (repo `sleep_bot`, package `waitlist`). It accepts calls only from https://sleep.kharlin.com. The rules for a contact are in both places: `clean()` here and `Contact.parse()` there.
- `?from=pdf` in the address is saved with the contact as its source.

Hosting: GitHub Pages, branch `main`, root. A push to `main` is live in a minute or two. `CNAME` keeps the domain: don't delete it.

Open it locally: `python3 -m http.server 8123`, then http://localhost:8123. Sending fails there, unless the server is started with `SITE_ORIGIN=http://localhost:8123` and `API` points to it.
