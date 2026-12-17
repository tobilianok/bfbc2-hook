# bfbc2-hook : la DLL du serveur privé Battlefield: Bad Company 2 de louisrousseaux.fr

EA a fermé les serveurs de Battlefield: Bad Company 2 en décembre 2023. Ce dépôt contient la DLL (`dinput8.dll`) qui
permet à une copie **achetée** du jeu (Steam, EA app, Origin) de se connecter à mon serveur privé,
`bc2.louisrousseaux.fr`, au lieu des serveurs d'EA disparus. Toute l'histoire, et comment rejoindre le serveur :
**[Bad Company 2 : j'ai rallumé les serveurs, et vous êtes invités](https://www.louisrousseaux.fr/blog/bad-company-2-serveur-prive)**.

C'est une copie d'[OpenFESLHook](https://github.com/GrzybDev/OpenFESLHook) de Marek Grzyb (GrzybDev), sous licence
LGPL-3.0-or-later, avec trois changements seulement.

## Ce qui change par rapport à OpenFESLHook

- **Adresse du serveur** : `wss://bc2.louisrousseaux.fr` est gravée par défaut dans la DLL, à la place du serveur
  public de l'auteur (`OpenFESLHook.vcxproj`).
- **Discord** : la présence Discord est désactivée par défaut (`src/config/settings.hpp`).
- **Compilation** : les workflows de l'auteur (actions tierces, signature distante) sont remplacés par
  `.github/workflows/build.yml`, qui compile sur un runner Windows de GitHub et publie la DLL avec son empreinte
  SHA-256.

Le premier commit est le code de l'auteur tel quel (`GrzybDev/OpenFESLHook@d27ae7c`, v0.2.0), pour pouvoir comparer.

## Ce que fait la DLL, et ce qu'elle ne fait pas

Je l'ai relue avant de l'installer chez moi et chez mes amis. En résumé :

- elle ne parle **qu'à une seule adresse**, celle du serveur (`bc2.louisrousseaux.fr`) ;
- elle **refuse** au jeu toute autre adresse : les anciens serveurs d'EA ou de PunkBuster ne sont jamais contactés ;
- **pas de télémétrie, pas de mise à jour automatique, rien de téléchargé** ;
- le vieux chiffrement du jeu (SSLv3) reste **à l'intérieur de votre PC** : sur internet, la connexion passe par le
  TLS moderne de Windows ;
- aucun mot de passe ni jeton n'est écrit dans ses journaux (désactivés par défaut).

## Installation

Téléchargez le zip de la [dernière version](../../releases/latest) et suivez le `LISEZ-MOI.txt` qu'il contient :
en résumé, `dinput8.dll` se pose à côté de `BFBC2Game.exe`. Sous Linux et Steam Deck (Proton), ajoutez
`WINEDLLOVERRIDES="dinput8=n,b" %command%` dans les options de lancement du jeu.

Le serveur est **privé** : un compte créé dans le jeu doit être validé à la main. Écrivez-moi via
[louisrousseaux.fr/contact](https://www.louisrousseaux.fr/contact) pour rejoindre la partie.

## Côté serveur

Le serveur maître est [OpenFESL](https://github.com/GrzybDev/OpenFESL) (GrzybDev, AGPL-3.0-or-later) à `f3bd71e`,
avec le correctif `serveur/openfesl-adresse-lan.patch` : un serveur de jeu ou un joueur situé sur le même réseau
local que le serveur maître est annoncé avec l'adresse publique du réseau, sinon les joueurs extérieurs recevraient
une adresse locale injoignable. C'est la seule modification du code d'OpenFESL.

## Licences

- `dinput8.dll` et ce code : LGPL-3.0-or-later (`LICENSE.md`, `GPL-3.0.md`), bibliothèques tierces dans
  `THIRD-PARTY-NOTICES.md`.
- Ce projet ne contient aucun fichier du jeu et ne contourne aucune protection : il faut posséder le jeu.
- Battlefield et Bad Company sont des marques d'Electronic Arts. Ce projet n'est ni affilié à EA ni approuvé par EA.
