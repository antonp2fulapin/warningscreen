# Veiligheidsscan — Waarschuwingsscherm

Waarschuwingsscherm (NL) dat een "banking trojan" detectiestroom simuleert:
knop → scan-loading → verontrustend rood waarschuwingsscherm met geluid.

## Bestanden

| Bestand | Beschrijving |
|---------|--------------|
| `shock.html` | Hoofdversie: professionele intro → scan-loading → rood waarschuwingsscherm met sirene (mp3) |
| `index.html` | Alternatieve agressieve versie (rood flitsend, zonder geluid) |
| `urgent.html` | Agressieve versie met Web Audio sirene (geen mp3-bestand nodig) |
| `urgent-professional.html` | Professionele rode versie, trage animatie, chime-geluid (geen mp3 nodig) |
| `professional.html` | Rustige, geloofwaardige bankstijl-melding (geen geluid) |
| `STREAMING-fire-alarm-siren-clean-crisp-bosnow-1-00-04.mp3` | Sirene-audio gebruikt door `shock.html` |

## Gebruik

Open `shock.html` in een browser. Klik op “Controleer nu op virussen”, wacht
op de scan en het waarschuwingsscherm verschijnt met geluid.

> Opmerking: browsers blokkeren audio-autoplay tot een gebruikersinteractie.
> In deze flow is dat geen probleem: de knop waarmee de scan start telt als
> gebruiksinteractie, waarna de sirene mag starten.

Live versie (GitHub Pages): zie het `gh-pages`-branchsitemap — open `shock.html`.
