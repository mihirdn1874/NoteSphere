# NoteSphere

**A shared study-notes app.** Give your notes as photos, scans or PDFs, and read everyone else's notes from one place. No installs, no build step. The whole app is a single HTML file.

> Designed and created by **Mihir**

---

## Features

- **Give notes:** pick a subject and add photos, scans or PDFs. They are shared under your name.
- **See notes:** browse a numbered list of everyone who has shared notes, open a name, and read their subjects.
- **Subjects:** create your own subjects (with an icon and colour). Subjects are visible to everyone.
- **Original quality:** photos up to 8 MB are stored exactly as uploaded. Larger ones are lightly resized (max 4096 px, 95% quality), so pages stay sharp when zoomed.
- **Swipe-and-zoom reader:** swipe or use the arrow keys to change pages, pinch, scroll-wheel or double-tap to zoom up to 400%.
- **Name as your password:** type your name to log in. The same name opens the same notes next time. Different people can use different names on the same device.
- **Liquid-glass interface:** Apple-style frosted glass, light and dark themes, and an animated background that reacts to your mouse or finger.
- **Friendly mascot:** tap the character on the login screen and it waves hello.
- **Works everywhere:** phones, tablets and desktops. Respects *reduce motion* settings.

## Quick start

1. Download `NoteSphere-shared.html` (rename it to `index.html` if you want to host it).
2. Open it in any modern browser.

By default it runs in **local mode**: notes are saved only in that browser (IndexedDB). To share notes between different people and devices, connect a free Firebase database.

## Share notes with everyone (Firebase setup)

1. Go to the [Firebase console](https://console.firebase.google.com) and create a free project.
2. Open **Build → Realtime Database → Create database** (any region).
3. In the **Rules** tab, set the rules below and press **Publish**:

   ```json
   { "rules": { ".read": true, ".write": true } }
   ```

4. Copy the database URL (it looks like `https://YOUR-PROJECT-default-rtdb.firebaseio.com`).
5. Open the HTML file, find this line near the top of the `<script>` and paste your URL between the quotes:

   ```js
   const DB_URL = 'https://YOUR-PROJECT-default-rtdb.firebaseio.com';
   ```

6. Save the file and host it (see below). Everyone who opens the page now shares the same notes.

## Host it on GitHub Pages

1. Create a new repository and upload the file as `index.html`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## How to use

| Step | What to do |
| --- | --- |
| 1 | Enter your name on the welcome screen. This is your login. |
| 2 | Choose **Give notes** or **See notes**. You can switch at any time. |
| 3 | **Give notes:** open a subject and add images or PDFs (drag and drop works on desktop). Use the buttons on a page to replace or delete it. |
| 4 | **See notes:** pick a number/name from the list, open a subject, and tap a page to read it. |
| 5 | Tap your avatar (top right) to log out and return to the name box. |

Names are not case-sensitive: `mihir` and `Mihir` open the same notes. Your notes stay saved after refresh and logout.

## Important notes

- **The name is not a real password.** Names are shown in the public *See notes* list, so anyone who types the same name can open, replace or delete those notes. Use it for friendly sharing among classmates, not for private data.
- **Open Firebase rules.** The rules above let anyone read and write the database. Do not store anything sensitive. For stricter control, add Firebase Authentication and tighten the rules.
- **Limits:** images up to 15 MB, PDFs up to 5 MB. Photos and PDFs are stored inside the database as base64, so very large collections will load more slowly.
- **Local mode** keeps notes only on the device and browser that created them.
- **Old uploads** made before the quality update keep their lower quality. Upload them again to get the full-quality version.

## Tech

- Single-file app: plain HTML, CSS and JavaScript. No framework, no build tools.
- Storage: IndexedDB (local mode) or Firebase Realtime Database over REST (shared mode).
- Fonts: Inter and Bricolage Grotesque from Google Fonts, with the Apple system font preferred.
- Background: a lightweight canvas animation that adapts to slower devices.

## Project structure

```text
.
├── index.html   # the entire app (NoteSphere-shared.html)
└── README.md
```

## Contributing

Ideas and pull requests are welcome. Please open an issue first to discuss big changes.

## License

Add your preferred licence here (for example MIT) and include a `LICENSE` file.

## Credit

Designed and created by **Mihir**.
