# Project instructions

This session is on Aimee's Mac. The repo is cloned at `/Users/aimeepratt/Fellers/bradfellers`. Work there. Do not use a cloud session. If this session is not already that local folder, stop and tell her to start a local session in `/Users/aimeepratt/Fellers/bradfellers`.

## Git

- The only branch to edit, commit, and push is `dev`.
- Do not create, switch to, or push any other branch. That includes `main` and branches named `claude/...`.
- If the checkout is not `dev`, run `git fetch origin` and `git switch dev` before editing. Pull when `origin/dev` has new commits.
- Commit only after she has looked at the preview and asked you to commit.
- Push only when she asks, and only to `dev`.

## Preview

Aimee does not use Terminal. Start the preview server yourself from `/Users/aimeepratt/Fellers/bradfellers`. Do not ask her to run a command.

```bash
python3 -m http.server 8000
```

Run that in the background from the project folder. If port 8000 is already in use, pick another port and use it in the links below.

Confirm the server responds before opening a page:

```bash
curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8000/
```

Open the pages in her own browser with the `open` command. Do not use an in-app browser. Give her these links, and wait until she has looked at the site before committing:

- [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- [http://127.0.0.1:8000/pricing/](http://127.0.0.1:8000/pricing/)
- [http://127.0.0.1:8000/holiday/](http://127.0.0.1:8000/holiday/)
