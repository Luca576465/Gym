# Notes per a canvis

- App web estàtica a GitHub Pages: https://luca576465.github.io/Gym/ (la G majúscula compta).
- Dades només a localStorage (gym.sessions, gym.cat, gym.rut, gym.draft). Còpia: Historial › Les meves dades (inclou la rutina).
- També funciona com a artifact de claude.ai: si existeix `claude`, desa a la base de dades de l'artifact i mostra la importació de la nota d'iCloud. Fora de claude.ai, aquestes parts queden amagades.
- A cada canvi, puja APPV (a index.html, secció auto-update) i "v" de version.json al mateix número, perquè les apps obertes es recarreguin soles.
- Si canvia la icona, canvia també el nom dels fitxers (icon-v3...) perquè el mòbil no faci servir la vella.
