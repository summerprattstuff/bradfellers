# Project instructions

## Git branch: always use `dev`

- All development happens on the `dev` branch. Do not create, switch to, or push any other branch (including auto-named `claude/...` branches) unless the owner explicitly asks.
- If a session starts on a different branch, switch to `dev` first (`git fetch origin dev && git checkout dev`) and pull the latest before editing.
- The owner reviews changes locally in the browser before anything goes to GitHub. Do not commit or push until the owner says to.

## Start of every chat: tell the owner these two things first

In the first reply of every new chat, before anything else, tell the owner:

1. **Choose your local machine from the location options - never the cloud.**
2. **Run this exact command in Terminal to start your local server:**

   ```bash
   cd ~/Documents/website/bradfellers && python3 -m http.server 8000
   ```

## Local preview server

- The owner runs the server themselves in Terminal (command above). Claude cannot start it: the Claude app is blocked by macOS from serving the Documents folder.
- Before opening a page, check the server responds (`curl -s -o /dev/null -w '%{http_code}' http://localhost:8000/`). If it doesn't, remind the owner of the command above.
- Open pages in the owner's own default browser (`open <url>`), never in a Claude in-app browser tab.
- Always write local links as clickable markdown links: [http://localhost:8000/](http://localhost:8000/), [http://localhost:8000/pricing/](http://localhost:8000/pricing/), [http://localhost:8000/holiday/](http://localhost:8000/holiday/).
