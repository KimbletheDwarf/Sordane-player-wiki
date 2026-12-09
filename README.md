# Skies of Sordane · Player Wiki

A private campaign wiki. Each player opens their own link and sees only what
their character knows. The DM edits everything from one page.

Everything in `data/` is encrypted. Nothing readable is stored in this repo.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The player wiki. Opens only with a personal link. |
| `dm.html` | The DM editor. Opens with the DM password. |
| `data/layer.json` | All notes, locked with the DM password. |
| `data/<character>.json` | One character's copy, locked with that player's key. |

## One-time setup

1. Create an empty **public** repository on GitHub (free GitHub Pages needs a public repo).
2. Push this folder to it:

   ```
   git remote add origin https://github.com/<user>/<repo>.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
   After a minute the site is live at `https://<user>.github.io/<repo>/`.
4. Create a fine-grained personal access token: **Settings → Developer settings →
   Fine-grained tokens**, limited to this one repository, with
   **Contents: Read and write**.
5. Open `https://<user>.github.io/<repo>/dm.html`, unlock with the DM password,
   click **GitHub**, and fill in the user, repository, branch `main`, an empty
   folder, and the token.

## Running a session

- **Edit:** open `dm.html`, pick a note, and write in "Everyone sees" or in one
  player's box. The right-hand side previews exactly what each player gets.
- **Who knows what:** each note has a **Who knows this** row of topics. Tick
  **Common knowledge** and everyone gets the full page. Tick only topics, and the
  players who have one of them get the full page while the rest get a short
  teaser. **Learned in play** gives everyone the full page in one click, and
  **Player topics** in the top bar sets which topics each character has.
- **Publish:** click **Save**. It runs the spoiler check, then writes the
  encrypted files to this repo. Players see the change about a minute later.
- **Send links:** click **Player links**, copy each one, and send it privately.
  The part after `k=` is the key, so don't post links in a shared channel.
- **Revoke a link:** click **New key** beside that player, then **Save**. The
  old link stops working and you send the new one.

## Editing on more than one computer

The DM page always loads the latest published notes, so you can edit from any
browser. The GitHub settings are kept per browser, so enter them once on each.
Run `git pull` here before changing the HTML files by hand, because every
**Save** adds commits on GitHub.

## Try it locally

```
python -m http.server 8000
```

Then open `http://localhost:8000/dm.html`. The pages need a web server; opening
the files directly from disk will not load the data.
