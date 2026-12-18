# sleep.kharlin.com

Placeholder page of the sleep course (KHSC): one text, one field, the button «Жду». Plan and decisions: iCloud `life/work/KHSC (Kharlin Sleep Course)/KHSC_waitlist_plan.md`.

- `index.html` – the whole page: CSS, the clouds (one WebGL shader), sending. No libraries, no build.
- `privacy.html` – how the contacts are handled.
- Contacts go to `POST https://meqbot.kharlin.com/api/waitlist` (repo `sleep_bot`, package `waitlist`). It accepts calls only from https://sleep.kharlin.com. The rules for a contact are in both places: `clean()` here and `Contact.parse()` there.
- `?from=pdf` in the address is saved with the contact as its source.

Open it locally: `python3 -m http.server 8123`, then http://localhost:8123. Sending fails there, unless the server is started with `SITE_ORIGIN=http://localhost:8123` and `API` points to it.
