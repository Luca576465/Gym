# Notes per a canvis

- L'app es diu Barbell Bird. El logo és un cap de gall blanc sobre vermell (icon-v3.svg).
- App web estàtica a GitHub Pages: https://luca576465.github.io/Gym/ (la G majúscula compta).
- Dades només a localStorage (gym.sessions, gym.cat, gym.rut, gym.draft). Còpia: Historial › Les meves dades (inclou la rutina).
- També funciona com a artifact de claude.ai: si existeix `claude`, desa a la base de dades de l'artifact i mostra la importació de la nota d'iCloud. Fora de claude.ai, aquestes parts queden amagades.
- A cada canvi, puja APPV (a index.html, secció auto-update) i "v" de version.json al mateix número, perquè les apps obertes es recarreguin soles. El número surt en petit a la part de sota de l'app ("Versió N", es llegeix d'APPV).
- Els canvis es fan i es pugen directament a `main`, sense pull request, perquè arribin al mòbil en un minut o dos (GitHub Pages publica sol).
- Després de cada canvi, digues a en Luca en quina versió queda l'app (p. ex. "Ara és la versió 5").
- Si canvia la icona, canvia també el nom dels fitxers (ara icon-v3; la següent, icon-v4...) perquè el mòbil no faci servir la vella.
- El gall (pestanya pròpia «Gall», al mig de la barra, damunt un pedestal lluminós fet amb Three.js). Mode creador: tocar 7 cops «Versió N» (gym.creador=1) mostra botons per veure els 10 nivells. models a gall/gall-*.glb (GALLF diu quin fitxer és cada nivell: 3b i 5b són els nivells 4 i 7) (Meshy, comprimits amb gltf-transform: webp 1024 + meshopt) i imatges de reserva gall-N.webp. Three.js ve de jsDelivr per importmap; si no carrega, es veu la imatge. Nivell = entrenaments (dies diferents) dels últims 90 dies, llindars a GALLT.
- Imatges de músculs: img/m-*.webp (fons negre, mode fosc) i img/c-*.webp (la mateixa figura retallada i aclarida, mode clar). Si se n'afegeix una, calen les dues. El tria mSrc() i es canvia sol en tocar el botó de mode.
- Rutina: el gall fa les preguntes d'una en una en un `<dialog id="coach">` (llista de preguntes a CQ; postures a gall/coach-hola|pensa|apunta|genial.webp). El gall no porta papada (wattle): en Luca no la vol.
