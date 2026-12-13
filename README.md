# Runic Notes

**Write a note. Get a link. That's it.**

No sign-up, no server, no tracking. Short notes live right inside the URL, so sending the link is sending the note.

![Preview](.github/preview.webp)

## Why you might like it

- **Share in one move.** Copy the link or show a QR code.
- **Lock it with a password.** AES-256-GCM, encrypted right in your browser.
- **Keep your files.** Drop a `.txt` in, save a `.txt` out.
- **Nothing to install.** One HTML file, plain JavaScript, zero dependencies.

## Good to know

Long notes don't fit in a link, so they're saved in your browser instead. Their links only open on the same device.

`Ctrl/Cmd + S` downloads the note, `Ctrl/Cmd + Shift + C` copies the link.

## Run it

```bash
git clone https://github.com/undefined-art/runic-notes.git
cd runic-notes
python3 -m http.server 8000
```

Then open http://localhost:8000.
