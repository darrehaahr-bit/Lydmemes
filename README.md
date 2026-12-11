# Lydmemes

Et soundboard med danske lydmemes. Tryk på en knap, så spiller lyden.

## Sådan tilføjer du en ny lyd
1. Læg mp3-filen i mappen `lyde/` (brug små bogstaver og bindestreger i filnavnet, fx `ny-lyd.mp3`).
2. Åbn `lyde.js` og tilføj en linje: `{ name: "Teksten på knappen", src: "lyde/ny-lyd.mp3" },`

## Gør siden offentlig (GitHub Pages)
Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save.
Efter et minut ligger siden på `https://<brugernavn>.github.io/<repo-navn>/`.
