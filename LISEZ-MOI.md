# bfbc2-hook

Copie d'[OpenFESLHook](https://github.com/GrzybDev/OpenFESLHook) (GrzybDev, LGPL-3.0-or-later) pour le serveur
privé Battlefield: Bad Company 2 de `bc2.louisrousseaux.fr`.

- Base : `GrzybDev/OpenFESLHook@d27ae7c` (v0.2.0), relue le 17/12/2026 (réseau, résolution des noms, TLS, lancement de
  programmes, registre, fichiers écrits). Premier commit = code amont tel quel, pour pouvoir comparer.
- Modifications :
  - adresse par défaut du relais : `wss://bc2.louisrousseaux.fr` au lieu du serveur public de l'auteur
    (`OpenFESLHook.vcxproj`, et passée aussi à MSBuild par le workflow) ;
  - présence Discord désactivée par défaut (`src/config/settings.hpp`) ;
  - workflows amont retirés (actions tierces en `@v1`, signature distante) et remplacés par
    `.github/workflows/build.yml`.
- La DLL compilée est l'artefact `dinput8` de chaque exécution du workflow, avec son empreinte SHA-256.

Installation : copier `dinput8.dll` à côté de `BFBC2Game.exe`. Sous Linux (Steam/Proton), option de lancement :
`WINEDLLOVERRIDES="dinput8=n,b" %command%`.
