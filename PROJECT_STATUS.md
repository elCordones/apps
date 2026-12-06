# PERS - apps - Estat i Documentació

## 1. Descripció i Especificacions del Projecte
- **Objectiu principal**: Repositori col·lecció d'aplicacions web educatives i utilitats desenvolupades amb *Vibe Coding* (tal com indica el `README.md` arrel).
- **Públic destinatari / Usuaris**: Docents, alumnes (Primària, ESO, Batxillerat i altres nivells) i usuaris generals per a utilitats locals (conversió d'imatges, simulador d'entrevistes).
- **Stack tecnològic**:
  - Majoritàriament aplicacions web client estàtiques (HTML5, CSS3, JavaScript ES6+ / Vanilla JS, Tailwind CSS via CDN en alguns casos, PWA amb `manifest.webmanifest` i `sw.js` a `Organitzador_taules`).
  - Una aplicació React + TypeScript + Vite (`Bingo_Matemàtiques`, amb `react` ^19.2.3, `react-dom` ^19.2.3, `typescript` ~5.8.2 i `vite` ^6.2.0).
  - Integració opcional amb API de Gemini en aplicacions de trivial/IA (`Jeopardy`, `qui_sap_que`) i emmagatzematge local (`localStorage`).
- **Arquitectura i fitxers clau**:
  - `README.md`: Descripció general del repositori.
  - `Bingo_Matemàtiques/`: Aplicació React + TypeScript + Vite (`App.tsx`, `constants.ts`, `types.ts`, `index.html`, `package.json`, `vite.config.ts`).
  - `Bingo_Mates/`: Versió SPA en un únic fitxer HTML (`Bingo_Mates.html`, `readme.txt`) de bingo matemàtic educatiu multi-idioma (català, castellà, anglès).
  - `Conversor/`: Conversor d'imatges 100% local al navegador (`Conversor.html`, `readme.txt`) amb suport per a JPEG, PNG, WEBP, GIF i HEIC/HEIF i descàrrega en ZIP.
  - `El_Gran_Dictat_Memòria_Visual/`: Joc interactiu per a PDI basat en el Mètode Gabarró (`index.html`, `favicon.png`, `README.md`) amb importació/exportació CSV, síntesi de veu i Web Audio API.
  - `Entrevista/`: Simulador d'entrevistes en format xat (`Entrevista.html`, `Readme.md` buit).
  - `Generador_Cromos/`: Eco-Duel, generador de cromos educatius de flora i fauna (`index.html`, `app.js`, `style.css`, `Readme.md`, `screenshot_app.png`) amb `localStorage` i `html2canvas`.
  - `Jeopardy/`: Joc de trivial amb IA (`Jeopardy IA.html`, `readme.md`).
  - `Organitzador_taules/`: PWA per a organització de taules i grups d'aula amb algorisme Hill Climbing i mode offline (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`).
  - `qui_sap_que/`: Concurs *Qui Sabe Què? 2.0 - Edició Jeopardy* (`index.html`, `favicon.svg`, `LICENSE.txt`, `readme.md` buit).

## 2. Estat Actual i Punt de Control (Darrera activitat git: 2026-06-19)
- **Estat general**: Repositori multi-aplicació funcional amb 9 carpetes d'aplicacions independents i sense fitxers de configuració globals d'integració contínua.
- **Funcionalitats completades**:
  - [x] Implementació de les 9 aplicacions independents al repositori (`Bingo_Matemàtiques`, `Bingo_Mates`, `Conversor`, `El_Gran_Dictat_Memòria_Visual`, `Entrevista`, `Generador_Cromos`, `Jeopardy`, `Organitzador_taules`, `qui_sap_que`).
  - [x] Darrers commits registrats a git:
    - `1b530a8` (2026-06-19): `Rename qui_sabe_qu_jeopardy.html to index.html`
    - `9da6e3c` (2026-06-19): `Add files via upload`
    - `48bdd25` (2026-06-19): `Create readme.md`
    - `05e43bc` (2026-06-17): `Update index.html`
    - `561c201` (2026-06-17): `Update index.html`
- **Punt exacte on ens hem quedat**:
  - El darrer commit (`1b530a8`) va reanomenar `qui_sabe_qu_jeopardy.html` a `index.html` dins de `qui_sap_que/`.
  - A l'arbre de treball actual (`git status -s`), hi ha un canvi pendent sense confirmar: `M qui_sap_que/README.md` (92 línies eliminades segons `git diff --stat`, deixant `qui_sap_que/readme.md` buit).
- **Decisions tècniques i incidències conegudes**:
  - `Entrevista/Readme.md` i `qui_sap_que/readme.md` estan actualment buits (1 línia en blanc).
  - Les llicències declarades a les aplicacions que en tenen són GNU AGPL v3 per al codi i CC BY-SA 4.0 per als continguts (`Conversor`, `El_Gran_Dictat_Memòria_Visual`, `Generador_Cromos`, `qui_sap_que`).
  - `Bingo_Matemàtiques` requereix `npm install` i una clau `GEMINI_API_KEY` a `.env.local` per executar-se en local amb Vite.

## 3. Full de Ruta d'Implementació (Roadmap / Propers Passos)
- **Tasques immediates per a la següent sessió**:
  - [ ] Revisar i decidir si cal confirmar o revertir l'esborrat pendent a `qui_sap_que/README.md` (`git status -s` mostra `M qui_sap_que/README.md`).
  - [ ] Completar la documentació bàsica dels fitxers `Entrevista/Readme.md` i `qui_sap_que/readme.md`, actualment buits.
- **Millores futures i backlog**:
  - [ ] Ampliar el `README.md` arrel amb un índex enllaçat cap a cadascuna de les 9 aplicacions del repositori.
  - [ ] Unificar la convenció de noms dels fitxers de documentació (`README.md` vs `readme.md` vs `readme.txt`) entre carpetes.
