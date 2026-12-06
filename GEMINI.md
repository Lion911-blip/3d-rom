---
description: Automatically commit and push every update to GitHub Pages (leu.no)
---

# Auto-publish til GitHub & leu.no

Hver gang filer i dette prosjektet (`3d-rom`) endres eller oppdateres, skal du **alltid automatisk** etter at endringene er verifisert:

1. Legge til, committe og pushe endringene direkte til `origin main` med Git:
   ```powershell
   $env:PATH = "C:\Program Files\Git\cmd;C:\Program Files\GitHub CLI;$env:PATH"
   Set-Location "C:\Users\Løve\.gemini\antigravity\scratch\3d-rom"
   git add -A
   git commit -m "<kort beskrivelse av endringen>"
   git push origin main
   ```
2. Oppgi i svaret at oppdateringen er pushet til GitHub og automatisk blir live på `https://leu.no/`.
