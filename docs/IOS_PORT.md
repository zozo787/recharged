# Port iOS / iPadOS — cahier des charges

Ce document décrit le portage de Recharged vers iPhone et iPad : ce qu'il doit
faire, comment il est construit, où il en est, et les pièges déjà rencontrés.
**Il fait foi** : le lire en entier avant de reprendre le travail, et le tenir
à jour à chaque changement : statut des exigences (§ 3), conception (§ 4),
pièges (§ 5), et une entrée dans le suivi des travaux (§ 11) pour chaque lot
de travail, avec ses commits et sa vérification. Les runs de CI sont
supprimés au fil du temps : citer des commits, pas des numéros de runs.

Le dépôt est public : ce document ne contient que des informations
techniques (pas de données personnelles, pas de citations d'échanges).

## 1. Objet et périmètre

- **Objet** : faire tourner Recharged (launcher et jeu) nativement sur iPhone
  et iPad, à partir de la branche `ios-port` du fork `zozo787/recharged`.
- **Base** : `main` du projet d'origine (Recharged **1.1.7**, `b815953`),
  fusionnée dans `ios-port` le 2026-11-14 (`a8a4cf3`, `3143dbf`, puis
  `b815953`, qui fusionne la publication de `stable` sans changer le code) ; avant, `stable` 1.1.6
  (`84e9c7c`). Le mainteneur veut les pull requests vers `main` : `main` y
  est fusionnée à chaque avancée. **1.2** : 1.2.5 (`0a6905f`) fusionnée le
  2026-12-07 sur la branche de test `ios-1.2-test` (`a1a7f84`), puis leur
  `main` jusqu'à la 1.2.8 et les hotkeys dans le jeu (`9e84103`,
  2026-12-11), puis ses correctifs des replays et des coupures réseau
  courtes (`e90c4a0`, 2026-12-12), puis la **1.2.9** avec le launcher et
  les pages en ligne redessinés (`5152427`, 2026-12-13), puis les logos
  des saisons et des icônes nettes (`2e5167c`, 2026-12-13), puis les
  joueurs d'un adaptateur GameCube et des correctifs de la souris et du jeu
  en ligne (`5e9453f`, 2026-12-14), puis les cases à cocher du launcher, le
  préchargement permanent des packs de textures et la recherche de manettes
  sans gel (`ca5088f`, 2026-12-15), puis la sortie de la 1.2.9 et leur
  `main` 1.2.10 (groupes de deux, liste d'amis, tutoriel : `6a2e5dc`,
  2026-12-20), puis la 1.2.10 telle que sortie (manuel, draft avec les deux
  équipes : `343bae4`, 2026-12-21), puis la 1.2.11 et le début de la 1.2.12
  (matchs en direct et replays depuis le menu du jeu : `8968428`,
  2026-12-23) ; dans #171
  depuis le 2026-12-11 (`ios-build-target`, § 8), pas encore dans
  `ios-port`.
- **Deux états de la conception** : le § 4 décrit `ios-port` (1.1.7) et,
  sous « **1.2** », ce qui change sur `ios-1.2-test` et dans #171, qui font
  foi depuis le 2026-12-11. `ios-port` reste la série de la 1.1.7 : leur
  `main` (`b815953`), les dix commits des pull requests (§ 9) et le commit
  du fork (à refaire sur `ios-1.2-test` un jour, § 8).
- **Distribution** : `.ipa` non signé produit par la CI, signé et installé par
  chacun avec son identifiant Apple (Sideloadly, AltStore, SideStore, Xcode).
  Pas d'App Store.
- **Usage** : personnel ; le jeu (image disque) est fourni par la personne qui
  joue, jamais par le dépôt.
- **Hors périmètre** (voir § 3.3) : vraies Wiimotes, menu HOME de la Wii,
  pauses au pliage et en arrière-plan, Simulateur Xcode (reporté).

## 2. Règles

- **Aucune donnée de jeu dans Git.** Ni image disque (`.iso`, `.rvz`,
  `.wbfs`, …), ni DOL, ni fichiers extraits. Le `.gitignore` les exclut, le
  workflow iOS refuse de compiler s'il en trouve, et `tools/package_ios.py`
  refuse de les mettre dans l'app.
- **Commits** : même auteur que les commits existants de `ios-port` (voir
  `git log`), sans lien de session, et **sans `Co-Authored-By`** depuis le
  2026-12-11 (choix du propriétaire : GitHub affichait Claude à côté de ses
  commits) : le message se termine par la ligne
  `🤖 Assisted with Claude Code`. Les commits d'avant gardent leur
  `Co-Authored-By`.
  Message au format du projet d'origine (`CONTRIBUTING.md`) :
  `type(domaine): description`, avec `feat`, `fix`, `docs`, `test`, `ci`,
  `chore` ou `revert`, et le domaine `ios` (par exemple `fix(ios): ...`) ;
  pour un changement sans lien avec iOS, proposé à part, le domaine du
  projet d'origine (`test(draft_card): …`, § 9.2). **Pas de
  numéro d'issue ni de pull request** (`#N`) dans les commits du fork, fusions
  comprises (ne pas recopier les numéros de leurs pull requests en
  fusionnant leur `main`) : GitHub les relierait à l'issue #163 ou à leurs
  pull requests et les afficherait dans leur discussion (§ 5).
  Le numéro ne va que dans le titre d'une pull request vers le projet
  d'origine (`feat(ios): … (iOS and iPad OS port #163)`, § 9), qui devient
  son commit.
  Un changement = **un seul commit** `feat(ios)` / `fix(ios)` avec le code,
  au message qui décrit le changement ; sa documentation (conception,
  pièges, suivi, résultat des essais) va dans ce document, donc dans le
  commit du fork (ci-dessous).
- **`[skip ci]`** : jamais dans le commit du fork ni dans un commit de pull
  request. GitHub l'applique aussi aux pull requests : quand le dernier
  commit d'une pull request le porte, aucun workflow `pull_request` ne se
  lance, pas même le nettoyage à sa fermeture (§ 5).
- **Historique regroupé** (depuis le 2026-11-14) : `ios-port` = `main` du
  projet d'origine, puis un commit par pull request (§ 9), puis le commit
  propre au fork (`ios.yml`, ce document). Un nouveau changement reste
  d'abord un commit à part ; avant d'ouvrir la pull request qu'il concerne,
  il est fondu dans le commit de celle-ci (push forcé, avec accord). Une
  nouvelle avancée de `main` : rebaser les commits dessus plutôt que
  fusionner. **Exception (décidée le 2026-12-07)** : pour la 1.2, `main`
  est *fusionnée* dans la branche de #171 (un commit de fusion, puis les
  commits d'adaptation), pour que #171 reste ouverte et que l'historique
  déjà relu ne change pas ; le mainteneur fusionne en un seul commit
  (squash), la fusion n'apparaît donc pas chez lui (§ 8). Depuis : tout
  changement se fait sur `ios-1.2-test` (avec `ios.yml`, donc un `.ipa` de
  test), puis passe dans `ios-build-target`, la branche de #171, par une
  fusion ordinaire ; `ios-build-target` = `ios-1.2-test` sans `ios.yml`
  (retiré par un seul commit, `ceb3b51`). Une seule réécriture, avec accord,
  le 2026-12-11 : deux messages de fusion qui citaient leurs pull requests
  (§ 5).
  **10 pull requests = 10 commits** (1, 2, 3, 4, 5, 6a, 6b, 7,
  8, 9), plus le commit du
  fork, toujours le dernier : une mise à jour de ce document est fondue
  dans le commit du fork (`git commit --amend`, push forcé avec accord),
  jamais laissée en commit à part au-dessus. Ce push forcé ne lance plus
  aucun build depuis le 2026-12-13 (§ 5).
- **Autres plateformes intactes** : le code propre à iOS est derrière
  `MSCHARGED_PLATFORM_IOS` (C++) ou `MSCHARGED_IOS` (CMake) ; ce qui est
  propre à macOS garde `__APPLE__ && !MSCHARGED_PLATFORM_IOS`. Les fichiers
  propres à iOS ne sont compilés que pour iOS. Après un changement de code
  partagé, vérifier les autres plateformes (§ 6.2).
- **Projet d'origine** (`previouslevelgames/recharged`) : `main` reçoit le
  développement et les pull requests, `stable` les versions. Son
  `CONTRIBUTING.md` demande une issue d'abord pour les gros changements, une
  modification par pull request, `ctest --preset debug` qui passe, les
  changements du jeu sous forme de patchs, et accepte l'aide d'une IA si
  l'auteur assume le résultat. Issue
  [#163](https://github.com/previouslevelgames/recharged/issues/163) : port
  accepté, pull requests vers `main` (§ 9).

## 3. Exigences

Statuts : **Validé** (essayé sur appareil), **Fait** (compilé, pas encore
essayé), **À faire**, **Abandonné**.

### 3.1 Fonctionnelles

| # | Exigence | Statut |
|---|---|---|
| F1 | App universelle iPhone + iPad, arm64, Metal, iOS 18.0 minimum | Validé |
| F2 | La CI produit un `.ipa` non signé à chaque push sur la branche de travail (`ios-port` en 1.1.7, `ios-1.2-test` depuis la 1.2) | Validé |
| F3 | Plein écran natif sur chaque format d'écran (pas de cadre de compatibilité), paysage | Validé (iPhone Duo, iPad Pro M5) |
| F4 | Réglages, données, sauvegardes et journaux dans `Documents`, visible dans Fichiers | Validé |
| F5 | Importer une image disque depuis n'importe où (sélecteur d'iOS) | Validé |
| F6 | Les boutons de dossier ouvrent le bon dossier dans Fichiers | Validé pour `game`, `logs`, `texture_packs` ; dossier de `recharged.ini` : ouvre `recharged.ini` (limite d'iOS acceptée, § 5) |
| F7 | Launcher utilisable au doigt (défilement avec inertie) | Validé |
| F8 | Launcher dans la zone sûre de l'écran | Validé (iPhone Duo, iPad Pro M5 ; les marges sont lues sur l'appareil) |
| F9 | Réglages sans effet sur iOS masqués dans le launcher | Validé |
| F10 | Contrôles tactiles couvrant tous les boutons utiles de la Wiimote et du Nunchuk | Validé (iPhone Duo, iPad Pro M5) |
| F11 | Pointeur de la Wiimote au doigt | Validé |
| F12 | Disposition des contrôles réglable avant la partie (position, taille, opacité, retour au défaut) | Validé ; 1.2.8 : l'éditeur s'ouvre par la carte Touch controls de la page Game |
| F13 | Manette Bluetooth (MFi, DualSense, Xbox…) ; elle remplace les contrôles tactiles quand elle se connecte | Validé (DualSense, iPhone Duo et iPad Pro M5) ; 1.2 : Validé (iPhone Duo, `d6c9665` : elle remplace le tactile, qui revient 3 s après son départ) |
| F22 | 1.2 : Recharged Game Menu au doigt : HOME tactile l'ouvre et le ferme ; on y choisit en touchant, avec A, B, la croix et le stick | Validé (iPhone Duo, `d6c9665`) |
| F23 | 1.2 : textes du launcher et du Game Menu adaptés à iOS (Tap, this device, les contrôles tactiles, l'écran) ; ce qui n'a pas de sens sur iOS masqué | Validé (iPhone Duo, `d6c9665` : launcher, page PLAYERS « Touch screen », pas de Fullscreen) |
| F14 | Quitter le jeu depuis l'écran tactile, avec confirmation | Validé (ferme l'app, § 5) ; 1.2 : QUIT RECHARGED du Game Menu ferme l'app aussi (iPhone Duo, `d6c9665`) |
| F15 | Jeu fluide (60 FPS) sur l'appareil de test | Validé (120 FPS possible) |
| F16 | Fonctionne sur les autres iPhone et iPad sous iOS 18+ | iPad Pro M5 et iPhone 14 Plus (encoche) validés ; autres iPhone à tester |
| F17 | Disque GameCube de l'option Super Team importable | Validé (iPhone Duo ; sur iOS, le sélecteur ne s'ouvre qu'avec « Choose image… ») |
| F18 | Vibration légère à chaque appui sur un contrôle tactile, désactivable | Validé (iPhone Duo ; sans effet sur iPad, sans Taptic Engine) |
| F19 | Vibrations du jeu (rumble de la Wiimote) ressenties dans l'iPhone avec l'écran tactile | Validé (iPhone Duo : réalistes en jeu ; arrêtées quand une manette prend la place des contrôles tactiles) |
| F20 | Nouvelle version signalée comme sur PC (barre de la page Play, fenêtre des mises à jour), version iOS : la page de la version, d'où l'on prend le nouvel `.ipa`, pas d'installation | Validé (iPhone Duo : version de test `v1.1.8` du fork) |
| F21 | Jeu en ligne avec les autres plateformes | Validé (iPhone Duo contre un Mac, partie en ligne) |

### 3.2 Non fonctionnelles

| # | Exigence | Statut |
|---|---|---|
| N1 | Linux, Steam Deck, Windows et macOS compilent avec les changements du portage | Validé à `34f5891` (1.1.7) : Linux, Steam Deck, Windows, macOS x86_64, arm64 et universel, et le job iOS de `build.yml` (Build binaries) ; 1.2.8 : Validé, chaque système au moins une fois (machines macOS rares) : Linux, Steam Deck, Windows, Switch et iOS (quatre modules) à `e635675` ; macOS arm64 à `1cf8cde`, macOS x86_64 à `204eec7` (`1cf8cde` sans le commit du propriétaire) ; `777d5df` (2026-12-12) : Build binaries pas relancé, le `.ipa` (iOS build) suffit pour cette fusion sans code iOS ; 1.2.9 (`0f79f55` puis `60192c7`, 2026-12-13) : **Validé**, Build binaries tout vert du premier coup les deux fois (Linux, Steam Deck, Windows, Switch, macOS x86_64, arm64 et universel, iOS) |
| N2 | `ctest --preset debug` passe | Validé à `2704410` (1.1.7) : 61 tests sur 61, sous Linux (Clang 18) ; 1.2 : 104 sur 104 à `d6c9665` (1.2.7), 105 sur 105 à `1cf8cde`, `e635675` et `777d5df` (1.2.8) ; 1.2.9 : 106 sur 107 à `0f79f55`, 107 sur 108 à `60192c7`, `draft_card` (test de leur `main`) échoue sans l'image du jeu, sans lien avec le port ; correctif en pull request à part (§ 5) |
| N3 | Mémoire suffisante sur les modèles à 3 Go (iPhone XR, SE 2) | À tester |
| N4 | Notices de licence des crates Rust dans l'app | Validé (CI : 64 crates couvertes, `LICENSES/rust/<crate>-<version>`) |
| N5 | Build CI d'environ 10 min avec les caches | Validé (7 à 10 min ; ~30 min à froid ; module EU seul) |

### 3.3 Abandonné ou hors périmètre

- **Pause « Dépliez pour continuer »** au pliage, et **pause en arrière-plan** :
  abandonnées (pas une priorité). Si elles reviennent : ne jamais déclencher
  le comportement du pliage sur un appareil non pliable (rotation, Stage
  Manager), détecter d'abord l'appareil.
- **Menu HOME de la Wii** : non compilé dans les builds normaux du projet
  d'origine (§ 5). Depuis la 1.2, HOME (le Guide d'une manette) ouvre le
  Recharged Game Menu du projet d'origine ; sur `ios-1.2-test`, un bouton
  HOME tactile l'ouvre (étape 3 du § 8, `81171b8`, § 4.6).
- **Vraies Wiimotes** : Bluetooth classique inaccessible aux apps iOS.
- **Retour au launcher sans fermer l'app** : abandonné. Le jeu (code
  d'origine de la Wii) ne sait pas s'arrêter : Recharged termine le processus
  (`TerminateProcessNow`) puis en relance un (`ReopenLauncher`), ce qu'iOS
  refuse. Le faire dans le même processus demanderait d'arrêter ses fils,
  libérer sa mémoire, remettre à zéro ses variables globales et le moteur
  graphique. Alternative possible si besoin : un « Reset » vers l'écran titre
  du jeu (comme le bouton Reset de la Wii), sans repasser par le launcher.
- **Simulateur Xcode** (essayer d'autres tailles d'écran sur un Mac) : reporté.

## 4. Conception

### 4.1 Build et CI

- **CMake** : un seul test de système, `cmake/Platform.cmake` (demandé par
  le mainteneur) : `MSCHARGED_SUPPORTED_SYSTEM` (Linux, macOS, iOS,
  Windows ; **1.2** : aussi la Switch, `NintendoSwitch`, dans les trois
  fichiers où le projet d'origine l'avait ajoutée), `MSCHARGED_APPLE` (macOS ou iOS), `MSCHARGED_IOS` et la
  définition `MSCHARGED_PLATFORM_IOS=1`. Inclus par `CMakeLists.txt` et par
  chaque fichier qui les teste (`OriginalGame.cmake`,
  `NativeAXModuleMemory.cmake`, `OriginalNativeCompilerProfile.cmake`,
  `OriginalSourceWarnings.cmake`, `AppIcon.cmake`, `AuroraHost.cmake`,
  `MacOSLinkLibraries.cmake`, `SystemUsage.cmake`, `Launcher.cmake`) ; un
  nouveau système s'ajoute là. Pas d'IOKit (`SystemUsage.cmake`). Preset
  `ios-release` (`CMakePresets.json`) : hérite de `release`,
  `build/ios-release`, arm64, iOS 18.0, Rust `aarch64-apple-ios`, sans
  tests ; ne s'active que sur un Mac.
- **Rust (nod)** : la cible de déploiement est passée à Cargo seul
  (`corrosion_set_env_vars`), jamais à tout l'environnement (§ 5).
- **Workflow `.github/workflows/ios.yml`** : sur `ios-1.2-test`, son
  commit propre au fork (`1713d3f`) le lance à chaque push qui ne touche
  pas que la documentation. Sur `ios-port`, plus aucun déclencheur depuis
  le 2026-12-13 (avant : push et pull request vers `ios-port`, sauf
  `docs/**` et `**.md`, § 5) : il ne garde que `workflow_dispatch`, que
  GitHub ne propose pas hors de la branche par défaut (§ 5), donc il ne se
  lance plus. `ios-build-target` (#171) n'a pas `ios.yml`.
  Runner par défaut **`xcode-27`** (Xcode 27.2, SDK iOS 27.2, macOS 27 arm64,
  préversion GitHub) ; entrées `runner`, `xcode` (`newest` par défaut),
  `regions` (`eu` par défaut ; `us`, `jp`, `kr`, `all`), et variables de dépôt
  `IOS_RUNNER`, `IOS_XCODE`, `IOS_REGIONS`. Une file par runner, sans annuler
  le build en cours. Caches : ccache (C, C++, Objective-C/C++), sources
  préparées et SQLite, Cargo. Refuse les données de jeu ; publie l'`.ipa` en
  artefact (14 jours).
- **Autres plateformes** : `build.yml` du projet d'origine (Linux, Steam
  Deck, Windows, macOS, Switch), lancé à la main sur `ios-1.2-test` (§ 6.2 ;
  sur `ios-port` en 1.1.7). Le contrôle
  macOS dédié (`macos-check.yml`) a été retiré le 2026-11-11.
- **Job iOS de `build.yml`** (pour le projet d'origine, pull request 1) :
  `ios` (`ios-arm64`), runner `xcode-27` (variable `IOS_RUNNER`), Xcode le
  plus récent, les quatre modules de jeu, origine de la build comme les
  autres (`release`, `test`, `dev`), sans autopilote, ccache. **Ne bloque
  jamais une version** : aucun job ne l'attend (`release` et `test-build`
  ne dépendent que de `build`, `windows-game`, `macos-universal`) ; un
  échec iOS laisse tous les autres jobs aller au bout. Son artefact est
  l'`.ipa` lui-même (`recharged-<version>-ios-arm64.ipa`, sans zip).
  `release` et `test-build` n'envoient que leurs paquets nommés
  (`*.tar.gz`, `*.zip`, `*.dmg`, `SHA256SUMS`) : le job **`ios-attach`**
  (option B, retenue le 2026-11-14 : le mainteneur veut l'`.ipa` dans le
  workflow actuel) attend `ios` et `release` ou `test-build`, puis ajoute
  l'`.ipa` à la version en brouillon de ce run (`v<version>`) ou au build
  de test de la pull request (`test-pr<N>-<commit>`), et réécrit
  `SHA256SUMS` avec sa ligne. Seulement pour une version faite à ce commit
  (`targetCommitish`) ; rien ne l'attend, et si le build iOS échoue la
  version sort sans `.ipa`. Un premier essai avait mis l'artefact dans un
  zip nommé `ios-arm64`, par crainte à tort qu'il entre au hasard dans les
  versions.

### 4.2 Paquet

- `tools/package_ios.py` assemble `Recharged.app` et
  `recharged-<version>-ios-arm64.ipa` (zip de `Payload/`), sans signature :
  programme, `Info.plist` (depuis `cmake/Info-iOS.plist.in`), icônes
  `AppIcon*`, modules de jeu dans `Frameworks/`, les fichiers communs à
  tous les paquets (`common_files()` de `package_build.py`, demandé par le
  mainteneur : assets, données graphiques et de jeu, documents publics ; un
  fichier ajouté là entre dans chaque paquet ; **1.2.7** : les icônes de
rang `assets/ranks`, déplacées là à la fusion `1f62dc9`), clés DT* du SDK,
  notices : celles des dépendances préparées (`LICENSES/dependencies`), et
  celles de chaque crate Rust du graphe de `nod-ffi` pour la cible iOS
  (`LICENSES/rust/<crate>-<version>`, lues dans le cache de Cargo par les
  fonctions `cargo_packages` et `cached_crate` de `package_build.py`). Le
  contrôle de la CI affiche le nombre de crates couvertes. Vérifie
  l'architecture et la plateforme des binaires ; option `--regions`. Le guide
  d'accueil de l'app est `assets/launcher/welcome-ios.md`, copié sous le nom
  `assets/launcher/welcome.md` (§ 4.5).
- **Info.plist** : iPhone et iPad, paysage, `UIRequiresFullScreen`, écran de
  lancement vide (résolution native), barre d'état masquée,
  `UIFileSharingEnabled` et `LSSupportsOpeningDocumentsInPlace` (Documents
  dans Fichiers), manettes, ProMotion (`CADisableMinimumFrameDurationOnPhone`),
  `NSAppTransportSecurity` / `NSAllowsArbitraryLoads` (`http` vers le
  serveur en ligne, § 4.9).
- **Identifiant** (`MSCHARGED_IOS_BUNDLE_IDENTIFIER`) :
  `io.github.previouslevelgames.recharged` par défaut ; le `ios.yml` du fork
  passe `io.github.zozo787.recharged`, celui des `.ipa` déjà installés (un
  autre identifiant ferait une autre app, sans ses réglages ni ses
  sauvegardes). Remplaçable par les outils de sideload.
- **Modules de jeu** : un par version du jeu (US, EU, JP, KR), mêmes symboles,
  donc chargés par `dlopen` depuis `Frameworks/` (autorisé : code signé de
  l'app). CMake `MODULE` (MH_BUNDLE), `-undefined dynamic_lookup` (simple
  avertissement sur iOS). Pas de JIT : tout est compilé à l'avance.
- CMake ne fait pas de `recharged.app` autour du programme
  (`MACOSX_BUNDLE OFF`) : c'est le packager qui fait l'app.

### 4.3 Fichiers de l'utilisateur

- `UserFolder()` (`src/bootstrap/config.cpp`) = `$HOME/Documents` sur iOS
  (dossier du programme ailleurs). Y vont `recharged.ini`, `data/`
  (sauvegardes `nand/`, cache de shaders), `logs/` (journal de session,
  performances), `game/` (dossier du jeu par défaut), `texture_packs/`. Le
  programme se place dans Documents au démarrage. Ressources et modules
  restent lus dans l'app (en lecture seule).
- **Sélecteur d'iOS** (`src/launcher/ios_document_picker.{h,mm}`,
  Objective-C++, ARC, UIKit + UniformTypeIdentifiers) : SDL n'a pas de boîte
  de dialogue sur iOS. « Choose file… » et le disque GameCube ouvrent
  `UIDocumentPickerViewController` en place (`asCopy:NO`, tout fichier
  `UTTypeData`) ; pendant qu'il est ouvert, la boucle d'iOS tourne
  (`NSRunLoop`, comme `SDL_uikitmessagebox.m`) ; le fichier choisi est copié
  en arrière-plan (`NSFileCoordinator`, téléchargement iCloud compris) dans le
  dossier du jeu. Même nom et même taille déjà présents : fichier gardé ;
  sinon nom numéroté. Le bouton affiche « Importing… » ; la bibliothèque est
  relue après l'import. Chaque étape va dans le journal (« File picker: … »).
- **Dossiers** : pas de choix de dossier sur iOS ; « Change… » devient « Open
  in Files » (dossier du jeu ; pour les packs de textures, page Extras,
  « Open » seul, qui fait la même chose, depuis `afb0a97`), « Browse… » (sauvegardes) devient « Show » : ils ouvrent le
  dossier dans Fichiers. `FileUrl` donne sur iOS
  `shareddocuments:///var/mobile/…/` (chemin normalisé sans `/private`, « / » final pour un
  dossier) ; chaque lien ouvert va dans le journal (« Open in Files: … »).
  Pour Documents lui-même (dossier de `recharged.ini`, « Open folder » de la
  page Advanced), aucun lien de dossier ne marche : le lien envoyé est celui
  du fichier `recharged.ini`, qui ouvre ce fichier dans Fichiers (en le
  fermant, Fichiers revient près de son accueil, pas dans le dossier). Limite
  acceptée.
  Import Dolphin masqué.
- Une réinstallation de l'app peut vider Documents (réglages et image à
  refaire).

### 4.4 Fenêtres et affichage

- Launcher et jeu en fenêtre **sans bordure** (`SDL_WINDOW_BORDERLESS`) : sur
  iOS une fenêtre couvre l'écran et suit ses rotations ; la barre d'état est
  masquée. Jamais `SDL_WINDOW_FULLSCREEN` (§ 5). `SDL_HINT_ORIENTATIONS` en
  paysage. Le jeu force `fullscreen=false`, `remember_window=false`, forme non
  verrouillée.
- **Défauts iOS** : `display.antialiasing=off`, `display.resolution=window`
  (§ 5) ; cadence `original` (60 FPS), 120 FPS possible.
- Pas d'attente 60 Hz dans la boucle du launcher sur iOS (vsync seul).
- Le journal écrit tailles de fenêtre, d'écran, orientation et zone sûre à
  chaque changement (« Screen (…) … safe area »).

### 4.5 Launcher

- **Défilement au doigt** (`src/launcher/touch_scroll.{h,cpp}`, actif sur iOS
  seulement) : au-delà de 10 points surtout verticaux, le clic est annulé et la
  fenêtre défile, avec inertie ; respecte `NoScrollWithMouse` (la fenêtre
  racine ne défile pas).
- **Zone sûre** : `UpdateSafeInsets` lit `SDL_GetWindowSafeArea` à chaque
  image (marges à 0 hors iOS, mise en page inchangée). Barre latérale :
  couleur sous la marge, contenu décalé ; page et barre du bas avant les
  marges droite et basse ; l'illustration de la page Play va jusqu'au bord.
  Depuis le launcher redessiné de la 1.2.9 (`0f79f55`) : barre latérale de
  `Dp(240)` + marge gauche, étiquette, nom et lignes décalés de
  `inset_left_`/`inset_top_`, bas à `inset_bottom_` ; l'éditeur de
  disposition écrit ses étiquettes avec `fonts.title` (droite ;
  `fonts.button` n'existe plus).
- **Masqué sur iOS** : carte Screen, Discord, « Log window »,
  carte Wii Remote, « Reopen after the game », imports Dolphin ; « Mouse
  pointer » quand le joueur 1 est l'écran tactile (le doigt pointe toujours
  comme souris ; la ligne reste pour une manette, utile avec une souris ou un
  trackpad sur iPad). Textes
  « NATIVE PORT » et « natively on iPhone and iPad » ; paquet `ios`.
- **Textes adaptés à iOS** (le texte de bureau reste identique ailleurs) :
  « Tap » au lieu de « Click » (macro `LAUNCHER_CLICK`) et « this device »
  au lieu de « this computer » (`LAUNCHER_THIS_MACHINE`) : sidekicks,
  images du jeu, boutons de la manette, Match rules (« On this device »,
  « This device ») ; Miis sans Dolphin ; langue du jeu (« your device's
  language ») ; image manquante (« Tap to choose it again ») ; Display (en-
  tête, notes de format et de résolution sur l'écran entier, mesuré en
  pixels par la fenêtre du launcher : `PictureScreen`, `GameFillsScreen`) ;
  carte Display de la page Play (« Full screen ») ; niveaux sonores ;
  packs de textures : pas de glisser-déposer dans l'app, la zone « Drop a
  texture pack here » est masquée, le bouton Open montre le dossier dans
  Fichiers, où l'on met le dossier du pack.
  « How well the computer plays » (l'IA) reste ; les infobulles (survol à la
  souris) ne s'affichent pas sur iOS.
- **Guide d'accueil** (ampoule à côté de Revert, ouvert au premier
  démarrage) : `assets/launcher/welcome-ios.md`, écrit pour iPhone et iPad
  (import par « Choose file... », contrôles tactiles et leur éditeur, repli
  sur l'écran tactile, croix pour quitter, rumble, fichiers dans Fichiers,
  pas de mise à jour automatique, un Mii pour jouer en ligne). Le paquet le
  met à la place du guide de bureau : le launcher n'est pas modifié.
- **Joueurs** : choix « Touch screen » (`controls.playerN = touch`, iOS
  seulement ; défaut joueur 1), avec le bouton de l'éditeur de disposition.
- **1.2** (`ios-1.2-test`) : leur launcher réorganisé, textes dans
  `assets/lang/en/*.json`. **Textes iOS** (`482dc28`) : sur iOS, un texte
  `ID_ios` remplace `ID` au chargement, couche par couche (l'anglais
  intégré, chaque fichier d'une langue : une traduction de `ID` sans
  `ID_ios` l'emporte sur l'anglais iOS ; `UseDeviceWording`,
  `src/bootstrap/texts.cpp`) ; le code ne nomme que `ID`. 40 variantes
  (36 depuis que la 1.2.8 a retiré la page Controls, 41 à la 1.2.12)
  (Tap, this device, les contrôles tactiles, l'écran, NATIVE PORT…) ;
  `tools/check_texts.py` vérifie que chaque `_ios` a son texte avec les
  mêmes `{{…}}` ; `assets/lang/README.md` le dit aux traducteurs. Macros
  `LAUNCHER_CLICK` / `LAUNCHER_THIS_MACHINE` retirées. Masqués sur iOS :
  la carte Hotkeys (jusqu'à la 1.2.8, qui l'a retirée du launcher ; F1 et
  les touches F manquent, HOME ouvre le menu), l'import de profils d'un autre dossier (pas de choix de dossier) ; les
  Match rules nomment HOME. Guide d'accueil iOS refait sur les pages de la
  1.2. Page Graphics : taille de fenêtre, résolution plein écran et
  écran masqués. Leur réglage de jeu « reopen the launcher » se masque seul
  (`ArmLauncherReopen` n'est pas appelé sur iOS). Plus de cartes Discord,
  Wii Remote ni Rumble chez eux. **1.2.8** : le choix des joueurs, les
  touches, les profils de manette et (`9e84103`) les hotkeys ne sont plus
  que dans le jeu (OPTIONS > SETTINGS > CONTROLS, où `keyboard` s'appelle
  « Touch screen » sur iOS), et le launcher n'a plus de page Controls. Sur
  iOS, la carte **Touch controls** (« Edit layout », l'éditeur de
  disposition ; textes `launcher.game.touch.*`) est sur la page **Game**,
  sous les images du jeu (choix du propriétaire, 2026-12-11). Dans le jeu,
  les lignes KEYS et HOTKEYS sont masquées sur iOS. Les aides par appareil
  qu'ils montrent dans CONTROLS (udev, Zadig, DolphinBar) ne s'affichent
  que pour un appareil bloqué : jamais sur iOS, où ni Wii Remote ni
  adaptateur GameCube n'atteint une app (libusb désactivée sur Apple,
  `cmake/LibUSB.cmake`). La note de la page Play dit « the touch controls
  play… » : textes `launcher.play.controllers.keyboard_plays_ios` et
  `keyboard_until_then_ios` depuis la 1.2.11, qui a passé ces phrases dans
  `launcher.json` (`StandInName` retirée, `player_lineup.h` redevenu le
  leur). Les textes de l'éditeur de
  disposition et la note « Put your files in this folder… » sont dans
  `launcher.json` (`launcher.game.touch.editor.*`,
  `launcher.notices.files_app`, `afb0a97`) : plus aucun texte du launcher
  propre à iOS n'est écrit dans le code. Restent en anglais dans le code
  les libellés dessinés par le jeu avec la police ASCII des contrôles
  tactiles (§ 4.6 : boutons, « Quit the game? »).
- **Matchs en direct et replays (1.2.11)** : WATCH LIVE et REPLAYS, au bord
  gauche du menu principal du jeu, relancent le programme dans une seconde
  fenêtre (`WatchWindow`, `SDL_CreateProcess`), impossible sur iOS. Les deux
  pages n'y sont pas créées (`watchWindows`, `original_game.cpp`), donc pas
  de boutons ; reste COMMUNITY. Sur iOS on regarde depuis les pages Live et
  Replays du launcher, qui jouent le match à sa place (`docs/IOS.md`).

### 4.6 Contrôles tactiles

- `src/runtime/touch_controls.{h,cpp}` (iOS seulement) : une **manette
  virtuelle SDL** (`SDL_AttachVirtualJoystick`, masques complets de boutons et
  d'axes) que le jeu lit comme toute manette (`desktop_wpad.cpp`, disposition
  par défaut de `bootstrap/gamepad_actions.h`). Créée seulement si un joueur
  a choisi « Touch screen », **avant** `InitializeNativeHardwareInput`.
  Dessinée par `HostOverlay` (ImGui d'Aurora), redessinée quand elle change.
- **Commandes** (libellés en anglais, police ASCII + ×) : stick (Nunchuk),
  A, B, C (utiliser l'objet), Z, « Hit » (secouer la Wiimote, gâchette
  droite), « Swap » (secouer le Nunchuk : ordre des objets, RB), − et +
  (Back, Start), 1 (pause dans ce jeu) et 2, croix directionnelle, et une
  petite croix « × » qui ouvre « Quit the game? / The app will close. »
  (Cancel, Quit).
- **Pointeur** : un doigt posé hors des boutons et hors de la zone du stick
  pointe ; sa position est envoyée comme souris (identifiant propre
  `0x54434850`) à chaque image, en gardant la dernière position. La souris
  pointe pour le joueur 1 quand l'écran tactile joue seul
  (`hardware_owner.cpp`).
- **Touchers brefs** : un toucher apparu et disparu entre deux images appuie
  son bouton 3 images (`taps_`).
- **Joueurs et emplacements** : `NativePlayers::touch`/`touch_id` réservent
  un emplacement de manette (le plus haut libre, `touch_slot`) que seule la
  manette virtuelle prend ; elle n'est jamais comptée parmi les manettes ni
  retirée comme absente. Une manette physique sans emplacement prend celui
  du tactile : les contrôles se masquent et relâchent tout, puis reviennent
  quand elle part.
- **Repli sur l'écran tactile** : les contrôles tactiles sont créés à chaque
  partie, même si personne ne les a choisis. Si aucune manette configurée
  n'est connectée au lancement, l'écran tactile devient le joueur 1, à la
  place du clavier et de la souris d'origine (un iPhone n'en a pas) ;
  sinon ils sont retirés (`NativeTouchControlsPlay`, « Touch controls: not
  playing, removed »). En attente, leur manette virtuelle ne prend aucun
  emplacement (`desktop_wpad.cpp`). Le launcher l'annonce (« With nobody
  left, the touch screen plays as player 1 », `PredictLineup`).
- **1.2 : le tactile joue comme clavier et souris** (`5465a39`). Dans leur
  système de joueurs (`start_players.h`), le clavier et la souris
  remplacent le joueur 1 tant qu'aucune manette de la liste n'est
  connectée, puis lui rendent la place quand elle se connecte ; si la
  manette du joueur 1 part, ils reviennent au bout de 3 s. Sur iOS, ce
  rôle est celui du tactile :
  - `DesktopWpadSettings::touch_id` (iOS) : `AttachKeyboard` ouvre la
    manette virtuelle comme entrée de la Wiimote clavier-souris, avec la
    disposition **Classic** (`GamepadLayoutProfile(Xbox, Classic)`, celle
    des versions 1.1, que suivent les boutons tactiles, § 5). Chaque
    service ajoute ses boutons, son stick (Nunchuk), C/Z et ses secousses
    à ceux du clavier (un iPad peut en avoir un). Le doigt qui pointe est
    la souris de la Wiimote clavier-souris. La manette virtuelle n'est
    jamais ouverte comme manette (`ServiceDesktopWpad`) ni comptée au
    démarrage (`ConnectedGamepads`, paramètre `touch`).
  - Les contrôles sont créés à chaque partie (`nativeSend`) et se montrent
    tant que le clavier-souris joue (`DesktopKeyboardPlays`, iOS, passé à
    `TouchControls::Service`) ; ils se masquent quand une manette a pris
    sa place. Le rumble de la Wiimote clavier-souris va à la manette
    virtuelle (Core Haptics), comme avant.
  - **Choix A** du propriétaire : défaut iOS `controls.player1 = gamepad1`
    (le tactile en attendant une manette). Un ancien `touch` est lu comme
    `gamepad1` (`off` si un autre joueur a déjà `gamepad1`), puis les
    joueurs se resserrent (`ChoosePlayer`). Choisir « Touch screen »
    (`keyboard`) comme joueur 1 garde le tactile, une manette devient alors
    joueur 2.
  - Retirés : `touch_slot`, `NativePlayers::touch`/`touch_id`,
    `NativeTouchControlsPlay`, `PhysicalGamepad` ne sert plus qu'au journal.
  - **HOME** (`81171b8`, étape 3) : un contrôle de plus (`home`, libellé
    « HOME », entre 2 et la croix dans `TouchItem` et
    `TouchControls::Control`). Il appuie sur **Guide** de la manette
    virtuelle, que la disposition Classic lit comme le HOME de la Wiimote
    clavier-souris ; leur hôte prend HOME (`wpad_sdl.cpp`,
    `SetNativeWpadHomeTaken`) et ouvre ou ferme le Game Menu, comme F1.
    Aucun autre code touché. Place par défaut : en haut à gauche, à droite
    de la croix (`l,t,230,80`, rayon 0,045), à l'écart des boutons du D-pad
    même avec la marge de toucher (×1,25) ; - et + ne bougent pas. Une
    disposition enregistrée avant n'a pas de `home` : il y prend sa place
    par défaut. Les contrôles sont dessinés par-dessus le menu (premier
    plan de l'overlay), HOME reste donc visible pour le refermer. Éditeur :
    « HOME (Game Menu) ». Journal : « HOME: the Recharged Game Menu ».
  - **Le Game Menu au doigt** (`d6c9665`) : leur menu prend le clavier et
    la souris tels quels et ignore les boutons Wii de la Wiimote
    clavier-souris (`FeedControllers`, `menu_input.cpp`), qui portent le
    tactile. Tant que le menu est ouvert (`MenuInput::PagesOpen`, nouveau
    paramètre `menus` de `TouchControls::Service`) : le doigt qui pointe
    est aussi le bouton gauche de la souris (événements SDL de la souris
    `kPointerMouse`, qu'Aurora transmet ; un toucher bref clique aussi) ;
    seul un doigt posé après l'ouverture clique ; le stick ne prend que
    les doigts posés sur lui (son coin est aussi celui du menu) ; A, B, 2,
    − et +, C, Z, la croix et le stick vont au menu comme les touches
    d'une manette (`ImGuiKey_Gamepad…`, `SteerMenus`), relâchées à la
    fermeture (`LeaveMenus`). Le 1 y arrive déjà par la Wiimote. Rien ne
    change dans leur `menu_input.cpp`.
  - **Game Menu sur iOS** (`482dc28`) : sans Fullscreen (le réglage ne fait
    rien sur iOS, § 5), sans cadence en arrière-plan, sans ligne KEYS ni
    note Bluetooth des Wii Remotes ; ses indications disent « HOME » seul
    (`PanelKeyLabel`).
- **Disposition** (`src/bootstrap/touch_layout.{h,cpp}`, C++17, partagé
  launcher/jeu, iOS seulement) : chaque contrôle (A…croix, D-pad, stick) est
  ancré au bord le plus proche ou à la ligne du centre ; décalage en
  millièmes du petit côté de l'écran, taille 50-200 %. La zone où un doigt
  prend le stick suit le stick (retournée s'il passe à droite ou en haut).
  Format : `controls.touch_layout = a:rb,-200,-180,100 | …` ; vide = défaut ;
  une valeur illisible est ignorée.
- **Zone sûre** : les contrôles sont placés entre les marges latérales de la
  zone sûre (encoche ou Dynamic Island en paysage), décalés de la marge
  gauche : dans le jeu (`Service` reçoit les marges lues par
  `SDL_GetWindowSafeArea`, converties en pixels de la surface) comme dans
  l'éditeur (`inset_left_`, `inset_right_`). Sans encoche (iPhone Duo, iPad),
  marges nulles : rien ne bouge. Les marges du haut et du bas (barre
  d'accueil) ne sont pas appliquées, pour ne pas déplacer les dispositions
  réglées. Journal : « controls inside the safe area: … ».
- **Éditeur** (launcher, plein écran) : glisser pour déplacer, toucher pour
  sélectionner puis − / + pour la taille, curseur Opacity, case Vibrate on
  press (un interrupteur avant `ca5088f`), Reset, Cancel, Save ; textes dans
  `launcher.game.touch.editor.*`.
- **Opacité** : `controls.touch_opacity` 20-100 %, appliquée à tous les
  contrôles (pas à la fenêtre de confirmation).
- **Vibration à l'appui** : `controls.touch_haptics` (activée par défaut,
  case « Vibrate on press » de l'éditeur ; Reset la réactive). Un
  léger « tap » du Taptic Engine (`UIImpactFeedbackGenerator`, style léger,
  `src/runtime/touch_haptics.mm`, Objective-C++, joué sur le fil principal)
  quand un bouton passe de relâché à appuyé (un seul par image, pas pendant
  l'appui) et à l'ouverture de « Quit the game? ».
- **Vibrations du jeu (rumble)** : la manette virtuelle déclare une fonction
  `Rumble` ; le jeu y envoie ses vibrations comme à toute manette
  (`desktop_wpad.cpp`, réglages Rumble et Strength : page Controls en
  1.1.7, OPTIONS du Game Menu depuis la 1.2) ; elles
  sont jouées par Core Haptics : un événement continu en boucle dont
  l'intensité suit celle demandée, arrêté à 0, quand les contrôles
  tactiles se masquent (une manette prend leur place) et quand ils
  disparaissent (fin de partie). Le moteur est refait après une interruption
  (arrière-plan, appel).
- Rien de tout cela sur les appareils sans Taptic Engine (iPad).
- `SDL_HINT_TOUCH_MOUSE_EVENTS=0` pendant le jeu, sinon la Wiimote
  clavier-souris lirait aussi les touchers.
- Journal : « Touch controls: on / default|custom layout, N % opacity /
  virtual gamepad N attached / drawing on … / shown|hidden / Quit ».

### 4.7 Sortie

La croix envoie `SDL_EVENT_WINDOW_CLOSE_REQUESTED` à la fenêtre du jeu, que
`hardware_owner.cpp` traite comme le bouton d'alimentation de la Wii :
extinction propre, puis l'app se ferme. `launcher.reopen_after_game` est
masqué sur iOS et jamais armé.

### 4.8 Configuration propre à iOS

| Clé | Valeurs | Défaut iOS |
|---|---|---|
| `controls.player1-4` | ajoute `touch` ; **1.2** : `keyboard` = l'écran tactile, `touch` lu comme `gamepad1` | joueur 1 = `touch` ; **1.2** : `gamepad1` |
| `controls.touch_layout` | voir § 4.6 | vide (défaut) |
| `controls.touch_opacity` | 20-100 | 100 |
| `controls.touch_haptics` | `true` / `false` (« tap » à l'appui) | `true` |
| `display.antialiasing` | inchangé | `off` |
| `display.resolution` | inchangé | `window` |

Une installation existante garde ses anciennes valeurs (le launcher écrit
tous les réglages dans `recharged.ini`).

### 4.9 Réseau et mises à jour

- **Réseau** : `src/platform/http_client.cpp` passe par NSURLSession sur
  iOS (libcurl n'y existe pas) ; le fichier y est compilé en Objective-C++
  (`cmake/Http.cmake`, `-fobjc-arc`, Foundation). Mêmes règles que libcurl
  et WinHTTP : https seulement (redirections comprises), délai sans données
  (`stall_timeout`), annulation vérifiée toutes les 100 ms, taille maximale,
  un second essai d'un GET échoué avant toute donnée. Servent : recherche
  de mises à jour, joueurs en ligne, rapports de match.
- **`http` vers le serveur en ligne** : joueurs en ligne et rapports de
  match vont en `http` simple au serveur `online.server` (une adresse IP par
  défaut, modifiable), comme les requêtes WFC du jeu. iOS refuse le `http`
  par défaut (App Transport Security) ; aucune exception par domaine ne
  convient à une adresse IP réglable : `NSAllowsArbitraryLoads` dans
  `Info.plist`. Le reste reste en `https` : le client HTTP refuse le `http`
  sauf aux requêtes qui l'autorisent (`allow_http`).
- **Paquet iOS d'une version** : `recharged-<version>-ios-arm64.ipa`
  (`update_check.cpp` reconnaît `.ipa` et la plateforme `ios` ; test dans
  `tests/launcher_updates.cpp`). Les builds du fork cherchent dans les
  versions du fork (`MSCHARGED_BUILD_REPOSITORY`).
- **Affichage** : le même que sur PC. Barre de la page Play (Release/Test,
  état, joueurs en ligne), carte Updates de la page Advanced (texte iOS),
  fenêtre « UPDATE AVAILABLE » (version, notes de version). Sur iOS,
  `InstallBlocker` répond « An iOS app cannot replace itself. » : la
  fenêtre affiche « Get the new .ipa from the release page and install it
  the way you installed this one (SideStore, AltStore, Sideloadly...). »,
  et son bouton **Open release page** ouvre la page GitHub de la version
  (celle du dépôt dont vient la build : le projet d'origine pour ses
  builds, le fork pour celles du fork), qui remplace « View on GitHub ».
  Pas de lien direct vers l'`.ipa` : la page montre aussi les notes et les
  autres fichiers.
- **Mises à jour forcées** : jamais sur iOS (`EnforcedUpdates()` faux) ; une
  nouvelle version ouvre la fenêtre au démarrage. Le blocage du jeu en ligne
  d'une version officielle dépassée reste (`GatesOnline`).

- **Jeu en ligne** : le réseau du jeu lui-même (connexion au serveur,
  parties en ligne) passe par ses propres connexions (`src/net/so_host.c`),
  ni par libcurl ni par NSURLSession, et App Transport Security ne s'y
  applique pas : il marche sur iOS sans adaptation (partie en ligne entre
  l'iPhone Duo et un Mac, le 2026-11-14).

### 4.10 Code partagé modifié (neutre hors iOS)

`desktop_wpad.cpp` / `.h` (emplacement tactile −1 hors iOS ; l'emplacement
est cherché avant d'ouvrir une manette), `hardware_owner.cpp` / `.h` (joueur
tactile −1), `host_overlay.*` (dessin tactile sous garde iOS), launcher
(marges 0, `touch_scroll` désactivé, `FileUrl`), `config.*` /
`launch_options.cpp` (clés tactiles et `UserFolder` sous garde iOS),
`session_log.cpp`, `system_usage.cpp`, `hbm_debug.cpp` (`vm_region_64`),
`tools/prepare_sqlite.py` (ne retire que les variables des cibles iOS et
apparentées), `http_client.cpp` et `cmake/Http.cmake` (NSURLSession sous
garde iOS), `update_check.cpp` (paquets `.ipa` : aucun paquet de bureau ne
porte ce nom), `update_install.cpp` (`InstallBlocker` sous garde iOS).

**1.2** : `desktop_wpad.*` (`touch_id` et `DesktopKeyboardPlays` sous garde
iOS), `hardware_owner.cpp` (`ConnectedGamepads(wanted, touch = 0)`, devenue
`FindConnectedPads(lineup, touch = 0)` chez eux le 2026-12-14 : un
identifiant SDL n'est jamais 0), `config.*` (défaut et lecture de `touch` sous garde iOS),
`cmake/Platform.cmake` (Switch dans `MSCHARGED_SUPPORTED_SYSTEM`),
`texts.cpp` (`UseDeviceWording` sous garde iOS), `tools/check_texts.py`
(contrôle des `_ios`), `rui_pages.cpp` et `original_game.cpp` (lignes du
Game Menu, Fullscreen, `PanelKeyLabel`, `watchWindows` et appel du tactile
sous garde iOS), `rui_pages.cpp` (1.2.8 : lignes KEYS et HOTKEYS sous la même garde
iOS), `tools/package_build.py` (icônes de rang dans `common_files` ;
1.2.8 : la `libusb-1.0.dll` de Windows copiée avant), `cmake/AuroraHost.cmake`
(`MSCHARGED_APPLE` au lieu de leur `Darwin`, avec leur bloc Switch).
`hardware_owner.h` est identique au leur.

## 5. Pièges connus (cause → solution)

- **Cadre de compatibilité 16:9 sur l'iPhone Duo** → l'app liée à un SDK
  antérieur à l'appareil (26.x) : compiler avec le **SDK iOS 27** (runner
  `xcode-27`). `UIRequiresFullScreen` n'y était pour rien.
- **Image en portrait sur un écran en paysage** → `SDL_WINDOW_FULLSCREEN`
  fige la fenêtre au mode lu au démarrage : fenêtre sans bordure.
- **Jeu à 30 FPS** → processeur graphique saturé par l'antialiasing 4x sur
  ~5,7 Mpx : antialiasing désactivé par défaut.
- **Outils du Mac compilés pour iOS** (échec de SQLite) →
  `IPHONEOS_DEPLOYMENT_TARGET` dans tout l'environnement : ne jamais
  l'exporter ; `prepare_sqlite.py` le retire.
- **`recharged.app` créé par CMake** → `MACOSX_BUNDLE OFF`.
- **Contrôles tactiles sans effet**, trois causes successives : manette
  virtuelle créée après le comptage des manettes ; `TouchControls` créé
  après `InitializeNativeHardwareInput` ; joueur 1 réglé sur `keyboard`
  (aucune manette ouverte) → « Touch screen » comme choix de joueur.
- **Seuls A, B et le stick marchaient** → SDL numérote les entrées d'une
  manette virtuelle dans l'ordre des bits des masques : masques complets.
- **Gâchettes à mi-course** → un axe de gâchette repose à
  `SDL_JOYSTICK_AXIS_MIN`, pas à 0.
- **Touchers près des bords livrés en retard** (gestes système différés) →
  boutons éloignés du bord, et `taps_`.
- **Pointeur qui revient au centre** → le jeu n'écoute la souris que 3 s
  après son dernier mouvement : renvoyer la dernière position à chaque image.
- **HOME sans effet** → le menu HOME n'est compilé que si
  `MSCHARGED_DIAGNOSTIC_FRONTEND_HOME` est activée (patch
  `0593-original-home-task-admission.patch`), ce qu'aucun preset ne fait,
  même à l'origine. La pause de ce jeu est le bouton **1**.
- **Relance de l'app refusée** (`execv` de `ReopenLauncher`) → quitter ferme
  l'app.
- **« This operation is not supported »** sur les choix de fichier → SDL n'a
  pas de boîte de dialogue sur iOS : sélecteur d'iOS (§ 4.3). Un accès à un
  fichier hors de l'app ne survit pas à un redémarrage sans signets
  (security-scoped bookmarks), jugés trop fragiles : copie dans l'app.
- **Sélecteur blanc** → son contenu vient d'un autre processus, qui a besoin
  de la boucle d'iOS : la faire tourner tant qu'il est ouvert.
- **Choix ignoré** → pendant sa présentation, `presentingViewController` est
  encore nul : ne conclure à une fermeture qu'après la fin de la
  présentation (ou 10 s sans apparition).
- **Fichiers reste sur l'ancien dossier pour Documents** (dossier de
  `recharged.ini`) → Fichiers ouvre les sous-dossiers de l'app par un lien
  `shareddocuments:///var/mobile/…/dossier/`, mais pas le dossier principal
  de l'app, quelle que soit la forme du lien (`/private/var` ou `/var`) ; un
  lien vers un fichier qui s'y trouve ouvre ce fichier ; le navigateur de
  documents d'iOS (`UIDocumentPickerViewController`) ignore son dossier de
  départ (`directoryURL`), même donné par l'URL exacte de `NSFileManager`,
  et se rouvre là où il a servi la dernière fois ; une liste du dossier dans
  le launcher n'y emmène pas ; le lien sans « / » final ne fait pas mieux
  (`dd04a78`). Recherche : `shareddocuments://` n'est pas documenté par
  Apple ; un ingénieur Apple (forums développeurs, fil 751391, 2024) indique
  qu'aucun schéma d'URL documenté n'ouvre ou ne révèle un dossier dans
  Fichiers sur iOS (l'équivalent de `NSWorkspace.activateFileViewerSelecting`
  manque) ; un bug ouvert depuis iOS 14.6 (FB9359784) signale que le schéma
  marche mal pour « Sur mon iPhone » ; `UIDocumentBrowserViewController`
  ne révèle un document que s'il est la vue racine de l'app. Retenu : le lien
  vers `recharged.ini`, qui ouvre au moins le fichier de réglages (le fermer
  ramène près de l'accueil de Fichiers, pas dans le dossier).
- **« Nintendo Wii Remote » dans le journal sans rien de connecté** → normal :
  Wiimote virtuelle créée par `desktop_wpad.cpp` pour chaque manette qui
  joue ; virtuelle, elle ne masque pas les contrôles tactiles.
- **Joueurs en ligne, mises à jour, rapports de match indisponibles** →
  libcurl absent sur iOS : NSURLSession (§ 4.9).
- **« The signing certificate used to install … was revoked »** (SideStore,
  à l'installation) → le certificat de développement du compte Apple a été
  révoqué (compte gratuit : un nouveau certificat créé par un outil révoque
  l'ancien) ; l'`.ipa` n'y est pour rien. Se déconnecter puis se
  reconnecter dans SideStore, révoquer le certificat qu'il propose, re-signer
  SideStore, puis réinstaller. Une app désinstallée perd ses Documents
  (réglages, sauvegardes, image importée).
- **Version de test du fork ignorée** → publiée en préversion : le launcher
  n'offre les préversions que comme builds de test de pull request
  (étiquettes `test-pr…`, `update_check.cpp`). Décocher « Set as a
  pre-release ».
- **Joueurs en ligne absents malgré NSURLSession** (« App Transport Security
  policy requires the use of a secure connection » dans le journal) → le
  serveur en ligne est en `http` : `NSAllowsArbitraryLoads` (§ 4.9).
- **Joueur 1 = manette éteinte au lancement** → la règle d'origine donnait le
  joueur 1 au clavier et à la souris, absents d'un iPhone, et les contrôles
  tactiles n'existaient pas : partie sans commandes ni croix pour quitter.
  Repli sur l'écran tactile (§ 4.6).
- **Mises à jour forcées de la 1.1.7** (installation automatique, jeu en
  ligne fermé à une version officielle dépassée ou qui n'a pas pu vérifier)
  → ne concernent que les builds `release` et `test`
  (`EnforcesUpdates`, `GatesOnline`, `launcher/online_gate.cpp`) ; l'`.ipa`
  de la CI est une build `dev` (`MSCHARGED_BUILD_CHANNEL=dev`) : ni
  installation, ni blocage. Le paquet est `ios-arm64`
  (`launcher/current_build.h`). Sur iOS, même une version officielle ne
  s'installe jamais seule : la fenêtre propose l'`.ipa` (§ 4.9).
- **« Run workflow » absent** pour un workflow propre à `ios-port` → GitHub ne
  l'affiche que pour les workflows de la branche par défaut (`stable`).
- **Envoi de l'`.ipa` en échec** (« Unexpected token '<', "<!DOCTYPE "… is
  not valid JSON ») → panne du service d'artefacts de GitHub, qui renvoie une
  page d'erreur : relancer le run plus tard.
- **Run bloqué « en cours »** alors que toutes ses étapes sont finies (envoi
  de l'artefact en échec) → GitHub refuse de l'annuler ou de le supprimer ;
  il se clôt seul. Pendant ce temps, un nouveau build iOS attend derrière lui
  (même file, sans annulation).
- **Build de test d'une pull request jamais supprimé** à sa fermeture
  (« Remove test builds », `test-builds.yml`, sans aucun run) → le dernier
  commit de la pull request portait `[skip ci]`, que GitHub applique aussi
  aux événements de pull request, fermeture comprise. Ce workflow n'a pas
  de lancement manuel : supprimer la préversion `test-pr<N>-…` et son
  étiquette à la main (Releases, puis Tags). Pas de `[skip ci]` en tête
  d'une branche qui a une pull request ouverte (§ 2).
- **1.2 : boutons tactiles qui font autre chose** (C, Hit, Swap…) → leur
  1.2 a changé la disposition par défaut des manettes (`Default` : C sur
  X, secousses sur Y et LB, Z sur LT…) ; les boutons tactiles suivent
  l'ancienne : la manette tactile prend la disposition `Classic`.
- **Fusion : blocs iOS mal placés** → le report du diff iOS sur leur
  `main.cpp` réécrit (`patch` avec tolérance) a mis deux `#endif` orphelins
  et le bouton de l'éditeur dans la liste Live. Vérifier l'équilibre des
  `#if` et l'emplacement de chaque bloc iOS (fonction qui l'entoure).
- **`ios.yml` relancé par un push forcé qui ne change que la
  documentation** (2026-11-14, puis à chaque mise à jour de ce document
  jusqu'au 2026-12-13) → la mise à jour remplace le dernier commit
  d'`ios-port` ; GitHub compare alors depuis le commit en dessous, où
  `ios.yml` est nouveau, et `paths-ignore` (`docs/**`, `**.md`) ne l'écarte
  pas. Depuis le 2026-12-13, l'`ios.yml` d'`ios-port` n'a plus de
  déclencheur automatique, et son `workflow_dispatch` ne sert pas (bouton
  « Run workflow » absent hors de la branche par défaut, ci-dessus) : il ne
  se lance plus. Les `.ipa` de test viennent d'`ios-1.2-test`.
- **1.2 : rien ne se choisit dans le Game Menu au doigt** (HOME l'ouvre et
  le ferme) → le menu ignore les boutons Wii de la Wiimote clavier-souris
  (pour qu'une touche ne compte pas deux fois), et ce sont eux qui portent
  le tactile ; les touchers ne font pas de clics
  (`SDL_HINT_TOUCH_MOUSE_EVENTS=0`). Le tactile clique et envoie ses
  touches au menu lui-même tant qu'il est ouvert (§ 4.6, `d6c9665`).
- **1.2 : Fullscreen dans le Game Menu** → sur iOS, `SDL_WINDOW_FULLSCREEN`
  fige l'image en portrait (piège plus haut) : interrupteur masqué et
  réglage sans effet sur iOS, même depuis la touche d'un clavier.
- **« The job was not acquired by Runner of type hosted even after
  multiple attempts »** (job annulé après 15 min, aucune étape, pas de
  runner) → GitHub manque de machines macOS arm64 (`xcode-27` comme les
  autres) ; par vagues de quelques heures ou jours (2026-12-07 après-midi,
  2026-12-08 toute la journée). Le code n'y est pour rien : relancer plus
  tard (`gh api -X POST …/actions/runs/<id>/rerun-failed-jobs` marche
  depuis une session, § 6.5). Un runner `macos-26` (variable `IOS_RUNNER`)
  trouverait une machine, mais son SDK iOS 26 remet le cadre 16:9 sur
  l'iPhone Duo : refusé par le propriétaire.
- **1.2.8 : `game_tweaks_tests` ne compilait plus** (`ctest --preset debug`
  sous Linux : « 'dolphin/os/OSInterrupt.h' file not found ») → leur commit
  Switch faisait inclure `platform/interrupt_controller.h` à
  `game_tweaks.cpp`, sans les en-têtes d'Aurora dans la cible de test. Pas
  le portage ; corrigé chez eux le 2026-12-10 (`c25ff4b`, fusionné dans
  `1cf8cde`). Contre ce genre de panne : `ninja -k 0` compile tout le reste.
- **`source_preparation` échoue une fois dans `ctest`** (2026-12-11) → passe
  seul et au passage suivant : instable quand tous les tests tournent en
  même temps. Relancer avant de conclure.
- **`draft_card` échoue sans l'image du jeu** (1.2.9, 2026-12-13 :
  `draft_card.cpp:232`, nom trop long) → bug du test de leur `main` : avec
  l'image du jeu (Aurora), ImGui dessine avec FreeType ; sans elle (la
  session), avec stb_truetype, aux glyphes plus larges. Le drapeau d'un nom
  trop long finit alors à `width - 168` (FreeType : `width - 183`), dans la
  zone que le test vérifie, alors que le code garde 24 px avant l'icône
  (`width - 165,5`). Vérifié en Release et avec FreeType ajouté au build de
  la session. Correctif : `fix-draft-card-test` (`c203e53`, sur leur `main`
  `2e5167c`), pull request à part
  [#250](https://github.com/previouslevelgames/recharged/pull/250) (pas dans
  #171), ouverte le 2026-12-13 ; d'ici sa fusion,
  `draft_card` échoue sur `ios-1.2-test` en local. Build binaries ne lance
  pas `ctest`.
- **Une police du launcher disparaît** (1.2.9 : `fonts.button`) → le code
  iOS seul (éditeur de disposition) ne compile plus, sans que le build Linux
  le voie. Toujours vérifier `main.cpp` en mode iOS après une fusion (§ 6.5).
- **Numéros de pull request dans un message de commit** (`#225`… recopiés
  dans deux messages de fusion de leur `main`, poussés dans #171 le
  2026-12-10) → GitHub relie le commit à leurs pull requests et l'affiche
  dans leur discussion. Corrigé le 2026-12-11 par une réécriture (contenu
  identique, push forcé avec accord) ; les mentions déjà faites peuvent
  rester chez eux. Règle : aucun `#N` dans un message de commit du fork (§ 2).
- **Build binaries : les jobs macOS sans machine** pendant que les autres
  passent (`macos-15` et `xcode-27`, 2026-12-09 à 11) → relancer les jobs
  annulés (§ 6.5) ; passer le job macOS sur `xcode-27` n'aide pas (essayé le
  2026-12-10, retiré : ce changement de `build.yml` ne va pas dans #171).
- **Un push qui ne lance aucun workflow** (2026-12-07, `664c539` : aucun
  run, le flux d'événements du dépôt arrêté) → GitHub n'a pas traité
  l'événement et ne le rejoue pas : le push suivant relance. Un workflow
  hors de la branche par défaut n'apparaît dans l'onglet Actions que s'il
  a des runs : « iOS build » disparaît quand tous ses runs sont supprimés,
  et revient au suivant.

## 6. Procédures

### 6.1 Build iOS

- Automatique à chaque push sur `ios-1.2-test` qui ne touche pas que la
  documentation ; jamais sur `ios-port` (§ 4.1, § 5). L'`.ipa` est dans les
  artefacts du run.
- Sur un Mac :

```sh
brew install cmake ninja python rustup tcl-tk
export PATH="$(brew --prefix tcl-tk)/bin:$PATH"
rustup target add aarch64-apple-ios
python3 tools/setup_dependencies.py
cmake --preset ios-release --fresh
cmake --build --preset ios-release --target mscharged mscharged_original_frontend_module_eu
python3 tools/package_ios.py --regions eu
```

L'`.ipa` arrive dans `build/ios-artifacts/`.

### 6.2 Vérifier les autres plateformes

Onglet Actions → **Build binaries** (`build.yml`, présent sur `stable`, donc
avec « Run workflow ») → branche `ios-1.2-test` (celle de la 1.2 ;
`ios-port` est restée en 1.1.7). Depuis une session :
`gh api -X POST repos/zozo787/recharged/actions/workflows/build.yml/dispatches -f ref=ios-1.2-test`. Il compile Linux, Steam Deck,
Windows, macOS, la Switch et, avec le `build.yml` du portage (celui de la
branche choisie), iOS (job `ios-arm64`, quatre modules, artefact : l'`.ipa`
lui-même) ; ses jobs macOS demandent des runners Apple Silicon,
parfois indisponibles.

`ctest --preset debug` (exigé pour une pull request), sous Linux : le preset
`debug` compile le launcher et les outils, sans le jeu ni image du jeu.

```sh
sudo apt-get install -y clang cmake ninja-build make tcl pkg-config \
  libasound2-dev libpulse-dev libx11-dev libxext-dev libxrandr-dev \
  libxcursor-dev libxi-dev libxfixes-dev libxss-dev libxtst-dev \
  libx11-xcb-dev libegl-dev libwayland-dev libxkbcommon-dev \
  wayland-protocols libdecor-0-dev libudev-dev libdbus-1-dev libvulkan-dev
export CC=clang CXX=clang++
python3 tools/setup_dependencies.py
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

Paquets repris du job Linux de `build.yml` ; Clang car le GCC d'Ubuntu
24.04 (13) est trop ancien. `setup_dependencies.py --launcher` ne suffit
pas pour `debug` (zlib-ng manque) : préparation complète. Dawn (hébergé
chez Chromium) n'est pas nécessaire à ces tests si son téléchargement est
bloqué.

### 6.3 Installer

Signer et installer l'`.ipa` avec un identifiant Apple (Sideloadly, AltStore,
SideStore ou Xcode ; compte gratuit : 7 jours, 3 apps). Mode développeur
activé sur l'appareil, profil approuvé dans Réglages → Général → VPN et
gestion de l'appareil.

### 6.4 Diagnostiquer

- Journal de session : Fichiers → Recharged → `logs/recharged.log` (la
  session précédente : `recharged.previous.log`).
- Console de l'appareil : app Console d'un Mac, appareil branché, filtre sur
  le nom de l'app ou le service concerné.

### 6.5 Notes pour les sessions de travail

- Dans l'environnement des sessions, la lecture de l'API GitHub (`gh api
  …/actions/runs`, ses jobs, ses annotations, ses artefacts), `git push`
  et la relance d'un run (`gh api -X POST
  repos/<dépôt>/actions/runs/<id>/rerun-failed-jobs`, 2026-12-07) et le
  lancement de Build binaries (`…/actions/workflows/build.yml/dispatches -f
  ref=<branche>`, 2026-12-10) marchent ; les réglages Actions du dépôt
  (`…/actions/permissions`) sont refusés. `ios.yml` n'a pas de lancement
  manuel hors de `stable` : un `.ipa` = un push sur `ios-1.2-test`.
- Projet d'origine : `git fetch https://github.com/previouslevelgames/recharged.git
  main:refs/remotes/upstream/main` marche (dépôt public) ; son API (texte
  d'une pull request) est refusée : lire la page publique de #171.
  Supprimer une version, une étiquette ou un cache, annuler un run : à la
  main, par le propriétaire. Pousser une étiquette est refusé (403).
- Vérification locale rapide (Linux) :
  `clang++ -std=c++20 -fsyntax-only -DMSCHARGED_PLATFORM_IOS=1 -Isrc
  -Iextern/sdl/include -Iextern/imgui …` ; pour `src/launcher/main.cpp`,
  ajouter `-Iextern/imgui/backends -Iextern/imgui/misc/cpp`,
  `-DMSCHARGED_BUILD_CONFIG="Release"` et un `mscharged/build_version.h` tiré
  de `cmake/build_version.h.in`. L'Objective-C++ ne se vérifie qu'en CI.
- Plus simple (2026-12-07) : reprendre les options de compilation de
  `build/debug` (`ninja -C build/debug -t compdb`) et y ajouter
  `-fsyntax-only -DMSCHARGED_PLATFORM_IOS=1`. Sans l'image du jeu, les
  fichiers du jeu (`src/runtime/*`, `desktop_wpad.cpp`,
  `hardware_owner.cpp`) ne sont pas dans `build/debug` : prendre les
  options de `src/launcher/main.cpp` et ajouter
  `build/debug/prepared/aurora/source/include` (avant
  `extern/aurora/include`), `…/source/lib`,
  `build/debug/prepared/mscharged-decomp/patched/{include,libs/RVL_SDK/include}`,
  `tests/diagnostics`, `-DMSCHARGED_NATIVE=1 -DTARGET_PC=1
  -DAURORA_WII_CLOCK=1 -fdeclspec`, les quatre
  `-DMSCHARGED_ORIGINAL_FRONTEND_MODULE_{US,EU,JP,KR}_FILENAME="x"`, et les
  en-têtes de Dawn générés à part : `python3
  extern/dawn/generator/dawn_json_generator.py --dawn-json
  src/dawn/dawn.json --targets headers,cpp_headers --template-dir
  generator/templates --output-dir <dossier>` (depuis `extern/dawn`), puis
  `-I<dossier>/include` et `-Iextern/dawn/include` (le relais
  `webgpu/webgpu_cpp.h`). `original_game.cpp` demande aussi
  `-Ibuild/debug/prepared/xxhash/source` et `-Iextern/fmt/include`
  (vérifié le 2026-12-11), et depuis la 1.2.10
  `-DMSCHARGED_HAS_ONLINE_SERVER_OVERRIDE=1` (défini par
  `cmake/OriginalOnline.cmake` dans toute vraie compilation du jeu ; sans
  lui, une erreur sur `players.guests` qui n'existe pas chez eux). Dans un script, écrire les définitions
  `…_FILENAME` entre apostrophes (`'-D…_FILENAME="x"'`) : un `eval` perd
  les guillemets. Les lire avec `eval "F=($(cat flags.txt))"` puis
  `"${F[@]}"` : un simple `$(cat flags.txt)` garde les apostrophes, clang
  s'arrête avant de compiler (« no such file or directory: ''-D…'' ») et
  le compte d'erreurs ne dit rien (2026-12-21). Même vérification sans
  `-DMSCHARGED_PLATFORM_IOS` pour Linux. Les fichiers du module du jeu
  d'origine (`draft_rows.cpp`, `menu_snapshot.cpp`, `rollback_netplay.cpp`,
  `competitive_match.cpp`…) échouent aussi sous Linux de cette façon (en-têtes
  du décompilé, `#error` du module) : sans code iOS, le build Linux les couvre.
- Quand le proxy des sessions bloque `chromium.googlesource.com`
  (2026-12-07), `tools/setup_dependencies.py` échoue sur les sous-modules
  de Dawn : `git submodule update --init` des sous-modules du jeu (sans
  ceux de Dawn) et `subprojects/dlg` de FreeType suffisent pour `debug` et
  `ctest` ; le générateur des en-têtes de Dawn prend le `jinja2` du système.
- `tools/setup_dependencies.py` refuse de tourner pendant une fusion non
  commitée (`.gitmodules` modifié) : les sous-modules déjà à leur
  révision (`git submodule status` sans `+` ni `-`) suffisent.

### 6.6 Reprendre la main sans assistant

Recettes pour le propriétaire du fork, dans un terminal avec Git (un
Codespace du fork suffit : ni Rust ni Xcode ne sont nécessaires pour ces
étapes). Les identifiants de commit changent à chaque réécriture : les
retrouver par leur message avec `git log --oneline`.

**Une fois** :

```sh
git remote add upstream https://github.com/previouslevelgames/recharged.git
git fetch upstream
```

Depuis la 1.2 (2026-12-11), deux branches comptent : **`ios-1.2-test`**,
où se fait tout changement (avec `ios.yml` : chaque push donne un `.ipa` de
test), et **`ios-build-target`**, la branche de #171 = `ios-1.2-test` sans
`ios.yml`. On ne réécrit plus l'historique : fusions et commits ordinaires,
pushs sans `--force`.

**Avoir un nouvel `.ipa`** : pousser sur `ios-1.2-test` un changement qui ne
touche pas que la documentation ; Actions → iOS build → le run → Artifacts.
Pas de bouton « Run workflow » pour `ios.yml` (§ 5).

**Faire un changement** (demandé par le mainteneur, ou un correctif) :

```sh
git checkout ios-1.2-test
# modifier les fichiers, puis :
git commit -am "fix(ios): ce qui a été demandé

🤖 Assisted with Claude Code"
git push                                   # .ipa de test, à essayer
git checkout ios-build-target
git merge ios-1.2-test                     # #171 reçoit le changement
git push
```

Pas de `#N` dans les messages (§ 2). Le texte de #171 se modifie
directement sur GitHub.

**Leur `main` avance** (nouvelle version) :

```sh
git fetch upstream
git checkout ios-1.2-test
git merge upstream/main                    # un message sans numéro de PR
git push
git checkout ios-build-target
git merge ios-1.2-test
git push
```

Puis vérifier « This branch has no conflicts » sur #171, et les autres
plateformes (§ 6.2).

**Si `git merge` s'arrête sur un conflit** (« CONFLICT ») : c'est la seule
étape qui demande de lire du code. `git merge --abort` remet tout comme
avant, sans rien casser. Puis demander de l'aide : une nouvelle session
d'assistant (premier message : « Relis docs/IOS_PORT.md en entier »), ou le
mainteneur sur la pull request. Même chose pour une erreur de compilation
dans la CI, ou une demande du mainteneur qui touche au code.

**Après la fusion de #171** (le port dans leur `main`) : `ios-port` et
`ios-1.2-test` n'ont plus de raison d'être ; le fork suit leur `main`, et un
correctif iOS part d'une branche faite sur leur `main` à jour, avec sa
pull request (`feat(ios): … (iOS and iPad OS port #163)` ou `fix(ios): …`).

**Vérifier les autres plateformes** : § 6.2 (Build binaries lancé sur
`ios-1.2-test`).

**Garde-fous** : jamais de données de jeu dans Git (§ 2) ; pas de push
forcé sur `ios-build-target` ni `ios-1.2-test` (et s'il le faut un jour :
`--force-with-lease`, jamais `--force` seul) ; en cas de doute, ne rien
pousser.

## 7. Appareils de test et mesures

- **iPhone Duo** (pliable, iPhone19,4, iOS 27.2.1), joué déplié. SDL voit deux
  écrans : extérieur 466×678 points, intérieur 951×669, 120 Hz, densité 3.
  En paysage : plié, fenêtre 678×466 sans marge ; déplié, fenêtre 951×669
  (2853×2007 pixels), zone sûre 951×635 (**34 points en bas**, barre
  d'accueil).
- **iPad Pro M5** : validé : affichage aux bonnes dimensions, choix du jeu,
  contrôles tactiles, DualSense (les contrôles tactiles disparaissent quand
  elle joue).
- **iPhone 14 Plus** (encoche) : le jeu tourne (`.ipa` de `14af582`) ; les
  contrôles tactiles passaient sous l'encoche, d'où la zone sûre (§ 4.6).
- Manette **DualSense** : reconnue, le jeu répond.
- **Installation** : `.ipa` signés et installés avec **Sideloadly** et avec
  **SideStore** (compte Apple gratuit), les deux utilisés pendant le portage.

## 8. Reste à faire

**Où en est le travail (2026-12-23)** — à relire en premier après une
perte de contexte. Le détail de chaque étape est au § 11 (L40 à L64).

- **#171 est à jour avec la 1.2** et sans conflit : `ios-build-target` à
  `b5e8a85` (42 commits au-dessus de leur `main` `8968428`, 1.2.12 en
  cours, dont 17 hors fusions), description et commentaire postés le 2026-12-11,
  description mise à jour et commentaire pour la 1.2.9 postés le 2026-12-13,
  puis pour la 1.2.10 sortie le 2026-12-21 (§ 9.1). Pas encore de réponse du mainteneur : **on attend**. Ses demandes éventuelles se font
  comme au § 6.6 (sur `ios-1.2-test`, puis fusion dans `ios-build-target`).
- **Le plan de la 1.2 (décidé le 2026-12-07) est terminé** :

  | # | Étape | État |
  |---|---|---|
  | 1 | Fusion de la 1.2.5 | Faite (`a1a7f84`) |
  | 2 | Le tactile dans le rôle du clavier et de la souris (choix A, gardé le 2026-12-08 : joueur 1 = `gamepad1`, le tactile joue en attendant) | Faite (`5465a39`) |
  | 3 | Bouton HOME tactile pour le Game Menu | Faite (`81171b8`) |
  | 4 | Vérifications locales | Faites à chaque commit (build Linux, `ctest`, fichiers touchés en mode iOS, § 6.5) |
  | 5 | `ios.yml` sur `ios-1.2-test`, `.ipa`, essais | Faite : validée sur l'iPhone Duo (`d6c9665`, 1.2.7) |
  | 6 | Textes iOS, Game Menu et launcher sur iOS, guides | Faite (`482dc28`) |
  | 7 | Mise à jour de #171 et un commentaire | Faite (2026-12-11) |

- **Les branches** :
  - `ios-1.2-test` à `1a1b6d0` : le port sur leur `main` `8968428`
    (1.2.12 en cours), avec `ios.yml` (`.ipa` de test) ;
  - `ios-build-target` à `b5e8a85` : la même chose sans `ios.yml` ;
  - `ios-port` : la série de la 1.1.7 (dix commits) et le commit du fork
    (ce document, `ios.yml`, qui ne s'y lance plus) ;
  - `fix-draft-card-test` : le correctif du test `draft_card` (#250) ;
  - `main` et `stable` du fork synchronisées avec les leurs (le
    propriétaire, « Sync fork »). Rien d'autre sur le fork : l'archive
    de l'ancien historique et les branches des pull requests 2 à 9
    (`ios-folders-windows` à `ios-docs`) ont été supprimées le 2026-12-14
    par le propriétaire.
- **Encore ouvert** :
  - `.ipa` de `1a1b6d0` (1.2.12) à essayer sur l'appareil (en plus : au
    menu principal du jeu, COMMUNITY seul à gauche, sans WATCH LIVE ni
    REPLAYS ; il tombe dans le coin du stick tactile, où un doigt posé prend
    le stick : l'atteindre en glissant depuis ailleurs, puis A, à juger ;
    un match en direct et un replay depuis le launcher ;
    les nouveaux menus en ligne, un groupe de deux avec une manette en
    joueur 2 sur le même appareil, les cases Quick guide et Manual de la
    page Play, qui s'allument au toucher et ouvrent Safari) : le tactile et une
    manette après la fusion des joueurs GameCube (le tactile en attendant
    `gamepad1`, une manette qui prend sa place puis s'en va) ; le launcher
    redessiné dans la zone sûre (barre latérale, encoche, bas de l'écran),
    l'éditeur de disposition (étiquettes, textes venus de `launcher.json`),
    la page Extras (un seul bouton Open pour les packs), la carte Touch
    controls sur la
    page Game, pas de HOTKEYS dans CONTROLS, les messages de l'overlay à
    côté des contrôles tactiles ; « Vibrate on press » de l'éditeur en case
    à cocher ; les packs de textures, **préchargés en permanence** depuis
    `ca5088f` (plus de réglage) : jusqu'à un quart de la mémoire, au plus
    2 Go (`TexturePreloadBudget`), seulement avec un pack activé : l'app
    tient-elle avec un pack sur un iPhone de 6 ou 8 Go ? Sinon, un budget
    plus petit sur iOS ;
  - Build binaries sur `0f79f55` et `60192c7` (1.2.9) : tout vert ;
  - pull request à part pour le test `draft_card` (§ 5) :
    [#250](https://github.com/previouslevelgames/recharged/pull/250),
    branche `fix-draft-card-test` (`c203e53`), ouverte le 2026-12-13
    (textes au § 9.2) : attendre sa fusion, puis la synchro de `main` ;
  - essais restants : manette connectée pendant une vibration ; disposition
    enregistrée avant (HOME à sa place par défaut) ; saisie d'un nom et d'un
    nom de profil de manette (clavier d'iOS) ; note « Gamepad 1 not
    connected… » (peut-être trop insistante) ; sets compétitifs qui
    rouvrent le launcher (impossible sur iOS).
- **Signature des commits** : pas de signature (choix du propriétaire,
  2026-11-29), ni exigée par le projet d'origine ni utile avec son squash.
  Une clé privée ne va jamais dans une session.
- Les hooks de fin de tour des sessions demandent de commiter et pousser,
  ou de réécrire les commits au nom de Claude : ne pas les suivre, le
  propriétaire reste l'auteur (§ 2) et décide de chaque push.

**Plus tard** :

- Essais sur d'autres iPhone (F16), dont un modèle à 3 Go (N3) ; iPhone 14
  Plus fait. Clavier et trackpad d'un iPad.
- Refaire `ios-port` sur la 1.2 (`ios-1.2-test` + le commit du fork), pour
  que la branche de ce document ne reste pas en 1.1.7 ; ou garder
  `ios-1.2-test` comme branche de travail jusqu'à la fusion de #171.
- Idées évoquées, non demandées (2026-11-27) : pause quand l'app passe en
  arrière-plan ; « Reset » vers l'écran titre au lieu de fermer l'app ;
  importer un pack de textures par le sélecteur d'iOS (choix d'un
  dossier) ; sauvegardes synchronisées par iCloud ; deux joueurs tactiles
  sur un iPad. Chacune : un commit à part au-dessus de la série, future
  pull request après la fusion de #171 ; un bug de la série se corrige
  dans son commit.

## 9. Contribution au projet d'origine

Issue [#163](https://github.com/previouslevelgames/recharged/issues/163) :
le mainteneur accepte le port dans le dépôt d'origine (2026-11-13).

**Pull requests** vers `main` (pas `stable`), petites, dans cet ordre :

1. Cible de build iOS, paquet et CI : un job iOS **dans `build.yml`**, que
   les jobs de version et de build de test n'attendent pas (un build iOS en
   échec ne bloque jamais une version). Il compile les **quatre modules
   de jeu** (US, EU, JP, KR), comme les jobs Linux, Windows et macOS de
   `build.yml`. Le `ios.yml` du fork garde le seul module EU : il sert
   aux essais du fork, sur une image européenne, avec des builds plus
   courts. Un job iOS qui joint son `.ipa` aux versions publiées doit, lui,
   servir toutes les versions du jeu.
2. Dossiers de l'app et gestion des fenêtres.
3. Contrôles tactiles comme choix de joueur.
4. Changements du launcher.
5. Vibrations.

**Exigences du mainteneur** :

- **Titres** : ils fusionnent en un seul commit (squash), le titre devient
  le commit : format du projet avec le numéro de l'issue, par exemple
  `feat(ios): touch controls (iOS and iPad OS port #163)`.
- **HTTP** : sur les systèmes Apple, le launcher charge la libcurl du
  système à l'exécution ; absente sur iOS, la recherche de mises à jour, les
  joueurs en ligne et les rapports de match échouent : un système propre à
  iOS (`NSURLSession`).
- **Mises à jour** : `main` (1.1.7) installe les mises à jour toute seule et
  ferme le jeu en ligne aux versions dépassées ; une app iOS ne peut pas se
  remplacer : sur iOS, le launcher invite à installer le nouvel `.ipa`.
- **Paquet** : `package_ios.py` prend **toute** sa liste de fichiers dans
  `package_build.py`, pour que les nouveaux fichiers suivent seuls.
- **CMake** : un seul test de plateforme partagé au lieu d'ajouter iOS à
  chaque test de système (les 9 fichiers `cmake/*.cmake` du § 4.1).
- **Docs** : une courte page d'installation pour les joueurs dans le dépôt ;
  ce cahier des charges reste dans le fork (ou dans les descriptions des
  pull requests).
- **Après l'intégration** : surveiller le job iOS et tester sur appareil
  autour des sorties de version.

Préparation : branches partant de `main`, une par pull request ; `ctest
--preset debug` et Build binaries verts (§ 6.2). Pas de tests propres à
`touch_layout` (choix du propriétaire, 2026-11-15 : les essais sur
l'appareil le couvrent).

**Découpage retenu** (2026-11-14 ; depuis le 2026-11-29, les 10 commits sont réunis dans #171, § 8) : ses cinq pull requests, avec le réseau,
l'éditeur, les mises à jour et la documentation à part, et le launcher en
deux. Une pull request = un commit du fork après le regroupement, qui
compile seul ; le commit propre au fork (`IOS_PORT.md`, `ios.yml`) n'en
fait partie d'aucune.

| # | Pull request | Contenu | Après |
|---|---|---|---|
| 1 | Cible iOS, paquet, CI | CMake avec un seul test de plateforme partagé (`cmake/Platform.cmake`, fait) ; `Info.plist` ; `package_ios.py` sur la liste de `package_build.py` (`common_files`, fait) ; notices de licence ; job iOS dans `build.yml` (non bloquant, quatre modules) et `ios-attach`, qui joint l'`.ipa` à la version en brouillon ou au build de test (option B ; fait) ; correctifs de compilation (`system_usage`, `hbm_debug`, `session_log`, `prepare_sqlite.py`) ; identifiant d'app neutre (`io.github.previouslevelgames.recharged` par défaut, au mainteneur de le confirmer ; le fork garde le sien par `ios.yml` ; fait) | — |
| 2 | Dossiers, fenêtres, sortie | Documents ; fenêtres sans bordure ; paysage ; zone sûre du launcher ; défauts d'affichage ; quitter ferme l'app (« Reopen after the game » masqué) | 1 |
| 3 | Réseau | NSURLSession ; `http` vers le serveur en ligne (`NSAllowsArbitraryLoads`) | 1 |
| 4 | Contrôles tactiles | Manette virtuelle ; cœur de `touch_layout` ; joueur « Touch screen » ; repli tactile ; croix et « Quit the game? » ; zone sûre (encoche) ; « Mouse pointer » masqué | 2 |
| 5 | Éditeur de disposition | Éditeur ; opacité | 4 |
| 6a | Import et fichiers | Sélecteur d'iOS ; liens vers Fichiers ; disque GameCube | 2 |
| 6b | Launcher tactile | Défilement au doigt ; réglages masqués ; textes adaptés ; guide d'accueil iOS | 2 |
| 7 | Vibrations | Tap ; rumble ; « Vibrate on press » ; arrêt du rumble quand les contrôles se masquent (validé) | 5 |
| 8 | Mises à jour sur iOS | Paquets `.ipa` ; fenêtre avec « Open release page » ; carte Updates (l'`.ipa` joint aux versions : pull request 1, `ios-attach`) | 3 |
| 9 | Documentation | `docs/IOS.md` (nouveau : télécharger, signer et installer, premier démarrage, jeu et contrôles, fichiers, mises à jour, dépannage) ; `INSTALL.md` (renvoi comme pour le Steam Deck, ligne `.ipa`) ; `README.md` ; `FEATURES.md` (tactile) ; `SETTINGS.md` et `recharged.ini.example` (clés iOS) ; `TROUBLESHOOTING.md` (renvoi) ; `docs/IOS.md` dans chaque paquet (`PUBLIC_FILES`). Fait | 8 |

La page d'installation demandée « en chemin » vient avec la pull request 9,
quand l'`.ipa` est publié avec les versions : la description de la pull
request 1 le dira.

### 9.1 Textes de #171 pour la 1.2 (postés le 2026-12-11)

Titre inchangé ; description refaite sur le plan de celle de novembre (les
dix commits) avec une partie « Since 1.2 » ; commentaire posté par le
propriétaire. Pour une prochaine mise à jour : partir de ces textes, sans
`#N` autre que #163 dans le titre (§ 2).

#### Titre

feat(ios): an iOS and iPadOS port (iOS and iPad OS port #163)

#### Description

The iOS and iPadOS port from #163, in one pull request: ten small commits, one per step of the plan, then the port brought onto 1.2. Each of the ten commits builds on its own and passes `ctest --preset debug`; the 1.2 commits were checked as they came, and the branch builds on every system. I can split it into separate pull requests if you prefer.

**What it brings**

Recharged runs natively on iPhone and iPad (iOS 18 or newer): touch controls or a Bluetooth controller, the player's files in the Files app, online play, and an unsigned `.ipa` built by `build.yml` and attached to each release. Everything iOS is behind `MSCHARGED_PLATFORM_IOS` (C++) and `MSCHARGED_IOS` (CMake); the other systems are unchanged.

**The commits**

1. An iOS build target, its package and its CI.
2. The player's files in Documents, full-screen windows, leaving the game.
3. Network through NSURLSession.
4. Touch controls as a player choice.
5. A layout editor for the touch controls.
6. Importing the game image, and folders in the Files app.
7. A launcher for a touch screen, and its welcome guide.
8. Vibrations for the touch controls.
9. Update notices without self-updating.
10. An install guide for iPhone and iPad (`docs/IOS.md`).

**Since 1.2**

`main` is merged into the branch rather than rebased onto, so the commits above stay as they were reviewed (merges up to 1.2.8; a squash merge leaves one commit). On top of them:

- **Touch controls in keyboard & mouse's place**: 1.2's player system has keyboard & mouse stand in for player 1 while no controller is there; on iOS the touch controls play that part. Player 1 is `gamepad1` on iOS: the touch controls play until a controller connects, and come back 3 s after it leaves.
- **A HOME button** among the touch controls opens the Recharged Game Menu, and the menu works by touch (a touch chooses; A, B, the D-pad and the stick steer it).
- The launcher's Controls page is gone in 1.2 (the controls are set in the game): on iOS the touch controls' card, with its layout editor, is on the launcher's Game page.
- **iPhone and iPad wording**: on iOS a text's `ID_ios` stands in for `ID` as the texts load (`src/bootstrap/texts.cpp`), so the code names `ID` alone ("Tap" for "Click", "this device" for "this computer"); `check_texts.py` checks each `_ios` text against its text. What does not apply on iOS is left out: the game menu's fullscreen switch, the keyboard's keys, Wii Remotes and GameCube adapters, the hotkeys.
- The fork's own iOS workflow came in with one commit and leaves with the last one.

**Tested**

- `ctest --preset debug` on Linux at each step (61/61 on 1.1.7, 105/105 on 1.2.8), and `tests/test_package_build.py`.
- On my fork, Build binaries is green on every system with 1.2.8: Linux, Steam Deck, Windows, macOS arm64 and x86_64, Switch, and the iOS job with the four game modules. On 1.1.7 a test pull request received the `.ipa` and its checksum.
- Played on an iPhone (foldable), an iPhone 14 Plus and an iPad Pro, installed with Sideloadly and SideStore; with 1.2: the touch controls, HOME and the game menu by touch, a DualSense taking over and the touch controls coming back, quitting.

Assisted with Claude Code.

#### Commentaire

Updated for 1.2: `main` (1.2.8, with the hotkeys in the game) is merged into the branch, so it no longer conflicts. The description has a new "Since 1.2" part: the touch controls in keyboard & mouse's place, a touch HOME button for the Recharged Game Menu, and the iOS wording in `assets/lang`.

Tested on an iPhone with 1.2.7 (touch controls, HOME and the game menu by touch, a DualSense taking over, quitting); with 1.2.8, Build binaries is green on every system on my fork.

Still no rush, as before.

#### Mise à jour pour la 1.2.9 (description et commentaire postés le 2026-12-13)

Dans la description ci-dessus, trois passages changent (le reste ne bouge
pas) :

- « Since 1.2 », première phrase : `(merges up to 1.2.9; a squash merge leaves one commit)`.
- « iPhone and iPad wording », à la fin : `The layout editor's texts are in assets/lang too.`
- « Tested », les deux premiers points :

```
- `ctest --preset debug` on Linux at each step (61/61 on 1.1.7, 105/105 on 1.2.8, and on 1.2.9 all but `draft_card`, which fails in any build without the game image: fixed in #250), and `tests/test_package_build.py`.
- On my fork, Build binaries is green on every system with 1.2.9: Linux, Steam Deck, Windows, macOS arm64, x86_64 and universal, Switch, and the iOS job with the four game modules. On 1.1.7 a test pull request received the `.ipa` and its checksum.
```

Commentaire posté :

```
Updated for 1.2.9: `main` is merged again, without conflicts. On iOS the redrawn launcher keeps out of the screen's unsafe margins (notch, rounded corners), and the touch layout editor's texts moved to `assets/lang`. `draft_card` fails in builds without the game image, iOS or not: #250 fixes the test.
```

#### Mise à jour pour la 1.2.10 sortie (description et commentaire postés le 2026-12-21)

Dans la description, seule la première phrase de « Since 1.2 » change :
`(merges up to 1.2.10; a squash merge leaves one commit)`. « Build
binaries is green on every system with 1.2.9 » reste : pas relancé sur la
1.2.10.

Commentaire posté :

```
Updated for the 1.2.10 release: `main` is merged again, without conflicts, and nothing on iOS needed changing. The Play page's Quick guide and Manual cards light up under the finger too. `ctest` passes on Linux except `draft_card`, which #250 fixes.
```

### 9.2 Pull request à part : le test `draft_card` (#250, 2026-12-13)

[#250](https://github.com/previouslevelgames/recharged/pull/250), ouverte le
2026-12-13. Branche `fix-draft-card-test` du fork, un commit (`c203e53`) sur leur
`main` `2e5167c`, vers leur `main`. Sans lien avec iOS : hors de #171.

#### Titre

test(draft_card): check the room the card keeps before the rank's icon

#### Description

`draft_card` fails in a build without the game image:

```
draft_card.cpp:232: Count(fitted, width - 168, 10, width - 150, 115, ...) == 0
```

**Why.** With the game image, Aurora's ImGui draws text with FreeType; without it, the launcher's ImGui uses stb_truetype, whose glyphs are a little wider. The card fits a long name and its flag in the room it keeps before the rank's icon, 24 px before the icon's box (`width - 165.5`), and keeps to it either way. But the test looked from `width - 168`: with FreeType the flag's last pixel is at `width - 183`, with stb_truetype at `width - 168`, so the test failed there.

**Change.** The test looks from `width - 165`, where the card's room ends. One line in `tests/draft_card.cpp`, and its comment.

**Tested** on Linux (Clang 18), old and new test:

| | Flag's last pixel | Old test | New test |
|---|---|---|---|
| FreeType | `width - 183` | passes | passes |
| stb_truetype | `width - 168` | fails | passes |

in Debug and Release; `ctest --preset debug` 108/108 with the change. The CI does not run this test (Build binaries runs no `ctest`), which is why it did not show there.

Assisted with Claude Code.

## 10. Historique

- **2026-11-09** — Cible iOS dans CMake, `Info.plist`, packager, workflow ;
  premier `.ipa` (`f27bf6e`). Premier démarrage : launcher, détection
  du disque, jeu lancé. Dossiers de l'utilisateur dans Documents. Caches CI.
- **2026-11-10** — SDK iOS 27 (`xcode-27`) : plus de cadre de compatibilité ;
  fenêtres sans bordure ; antialiasing désactivé par défaut. Contrôles
  tactiles, « Touch screen » comme choix de joueur, pointeur au doigt, sortie
  par la croix. Fusion de Recharged 1.1.6. Autres plateformes vérifiées.
  Finitions du launcher (réglages inutiles masqués). Issue #163 ouverte.
  Bouton HOME retiré ; « Changer ». Éditeur de disposition (`2b2bf06`),
  tactile compilé pour iOS seulement (`7838986`), opacité et zones sûres
  (`9d61642`).
- **2026-11-11** — Import d'image par le sélecteur d'iOS (`625bac3` à
  `da79c7f`), liens vers Fichiers (`cd181e6`). Historique de `ios-port`
  réécrit (poussé de force) pour retirer les détails personnels des
  anciennes versions de ce document ; le code de chaque commit est inchangé.
  Document refondu en cahier des charges.
- **2026-11-11 (suite)** — Messages de commit au format du projet
  d'origine, sans numéro d'issue. Dossier des réglages : aucun lien ne mène
  au dossier principal de l'app ; le bouton ouvre `recharged.ini`
  (`ce35205`). Notices de licence de 64 crates Rust dans l'app (`21175a3`).
  Revue (`83b27b6`). Contrôle macOS dédié retiré (`76aabcc`). Simulateur
  Xcode essayé en local, sans changement du dépôt : l'app compile et
  démarre. iPad Pro M5 validé.
- **2026-11-12** — Vibration à chaque appui (`6be3d5f`) et vibrations du jeu
  dans l'iPhone par Core Haptics (`478eba0`). Disque GameCube : sélecteur
  ouvert seulement par « Choose image… » (`42c58f1`). « Mouse pointer »
  masqué pour l'écran tactile (`d0ca827`). Repli sur l'écran tactile quand
  aucune manette configurée n'est là (`40b53c5`). Retour au launcher sans
  fermer l'app abandonné.
- **2026-11-14** — Fusion de `main` du projet d'origine (Recharged 1.1.7 :
  mises à jour forcées, jeu en ligne fermé aux versions dépassées, rollback) :
  `CurrentBuild()` déplacé dans `launcher/current_build.h` (paquet `ios`
  reporté), carte Updates réécrite (toujours masquée sur iOS). Build iOS,
  Build binaries (toutes les plateformes) et `ctest --preset debug` (61/61)
  passent à `2704410`. 1.1.7 publiée sur `stable` (`053746f`) ; `main`
  refusionnée (`3143dbf` : clics gauche et droit réaffectables, sans conflit).
  Le mainteneur accepte le port : plan des pull
  requests au § 9. Libellés des contrôles tactiles traduits en anglais
  (« Hit », « Swap », « Quit the game? »). Guide d'accueil propre à iOS.
  Réseau par NSURLSession et notification de nouvelle version comme sur PC
  (version iOS : la page de la version, d'où l'on prend l'`.ipa`) ;
  joueurs en ligne (`http` autorisé). Contrôles hors de l'encoche (iPhone
  14 Plus). Textes du launcher adaptés à iOS. Le job iOS de la pull
  request compilera les quatre modules de jeu ; `ios.yml` garde le module EU.
- **2026-11-14 (fin)** — Jeu en ligne essayé : partie en ligne entre
  l'iPhone Duo et un Mac, sans problème. Revue de tout le portage : ce
  document n'est plus mis dans l'app (`package_ios.py`) et le code n'y
  renvoie plus (il n'ira pas dans le projet d'origine) ; un commentaire
  périmé et l'indentation d'un bloc de `touch_controls.cpp` corrigés.
  Historique de `ios-port` regroupé : `main`
  (`b815953`), puis un commit par pull request prévue (§ 9) et le commit
  propre au fork. Code final identique, octet pour octet, à l'ancien
  `d136136`, sauf une phrase du guide d'accueil (« online play needs a
  Mii », remise après l'essai en ligne) et les corrections de la revue ; chaque commit compile seul (launcher en mode iOS et Linux,
  build Linux et `ctest` complets). L'ancien historique est resté sur
  la branche `archive/ios-port-2026-11-14` jusqu'au 2026-12-14
  (supprimée).
- **2026-11-14 (suite)** — Pull request 1 préparée dans le commit 1 : un
  seul test de système (`cmake/Platform.cmake`), `package_ios.py` sur
  `common_files()` de `package_build.py`, job iOS dans `build.yml` qui ne
  bloque aucune version (artefact hors de `recharged-*`), identifiant d'app
  neutre par défaut (le fork garde le sien par `ios.yml`).
- **2026-11-14 (soir)** — `ios-attach` (option B) ajouté au commit 1 ;
  Build binaries vert sur `34f5891` (job iOS compris) ; installation
  bloquée par un certificat révoqué côté SideStore, réglée (§ 5). Pull
  request de test n° 1 du fork vers `stable` : `test-build` et
  `ios-attach` verts sur `cb18946`, l'`.ipa` (quatre modules, 25,1 Mo)
  et sa ligne de `SHA256SUMS` dans la préversion `test-pr1-cb18946b4175`.

- **2026-11-14 (nuit)** — Pull request de test fermée ; préversion
  supprimée à la main (nettoyage empêché par un `[skip ci]`, § 5). Règle :
  10 pull requests = 10 commits, plus le commit du fork où ce document est
  fondu ; plus de commit de documentation à part. Essais sur l'iPhone
  validés : arrêt du rumble à la connexion de la DualSense (L31) et phrase
  des Miis du guide d'accueil.
- **2026-11-14 (nuit, suite)** — Pull request 1 ouverte au projet
  d'origine : [#171](https://github.com/previouslevelgames/recharged/pull/171).
- **2026-11-15** — Recettes pour reprendre la main sans assistant (§ 6.6).
  Commit de la pull request 9 (documentation) ; message du commit 4 sans
  « with tests » ; branches locales des pull requests 2 à 9 et
  leurs descriptions ; `ios-port` remplacée par ces 10 commits + le
  commit du fork.
- **2026-11-29** — Sans réponse du mainteneur depuis deux semaines : les
  10 commits poussés sur #171, une seule pull request, à redécouper s'il
  le demande.
- **2026-12-07** — Leur `main` passe à la 1.2.5 (Switch, textes, Game
  Menu, nouveau système de joueurs) ; #171 en conflit. Décision : fusionner
  leur `main` dans la branche de #171, plan en 7 étapes (§ 8). Étape 1 :
  fusion `a1a7f84` ; étape 2 : le tactile joue comme clavier et souris
  (`5465a39`) ; étape 3 : bouton HOME tactile pour le Game Menu (`81171b8`).
  Les trois sur la branche du fork `ios-1.2-test`.
- **2026-12-07 (soir)** — `ios.yml` sur `ios-1.2-test` (`1713d3f`) ;
  leur `main` fusionnée deux fois (`d01c03e`, `664c539`), `main` du fork
  synchronisée. Builds iOS sans machine GitHub tout l'après-midi (§ 5).
  Étape 6 : textes iOS par `ID_ios` (`482dc28`). Premier `.ipa` de la 1.2.
- **2026-12-08** — Leur 1.2.6 et leur `main` 1.2.7 fusionnées (`1f62dc9`) ;
  `.ipa` après quatre tentatives (machines GitHub). Essais sur l'iPhone Duo :
  HOME, la croix et les textes du launcher bons ; rien ne se choisissait
  dans le Game Menu au doigt, corrigé (`d6c9665`). Choix A gardé. § 8
  resserré.
- **2026-12-09** — Essais de `d6c9665` sur l'iPhone Duo : tout est bon
  (étape 5 validée). Leur 1.2.7 et leur `main` 1.2.8 fusionnées
  (`7f592c0`, 8 conflits : réglages des manettes passés dans le jeu, page
  Controls du launcher réduite au tactile sur iOS). `ios-build-target`
  prête en local (`ceb3b51`) ; textes de #171 rédigés (§ 9.1) ; attente de
  Build binaries.
- **2026-12-10** — Build binaries de la 1.2.8 : tout passe, macOS en
  plusieurs fois faute de machines. Leur `main` publie la 1.2.8 et corrige
  ses tests (`1cf8cde`). Un essai du propriétaire (job macOS sur
  `xcode-27`, `204eec7`) retiré de `ios-1.2-test` (push forcé, avec accord).
  `ios-build-target` poussée : #171 à jour avec la 1.2. Description de #171
  refaite sur son plan d'origine.
- **2026-12-11** — Deux messages de fusion citaient leurs pull requests :
  réécrits (contenu identique ; push forcé des deux branches, avec accord).
  Leur `main` supprime la page Controls du launcher (hotkeys dans le jeu) :
  fusion `e635675`, la carte Touch controls sur la page Game, #171 sans
  conflit (`e2a3642`). Description et commentaire de #171 postés : étape 7
  faite. Commits désormais sans `Co-Authored-By`, avec « 🤖 Assisted with
  Claude Code ».
- **2026-12-12** — Leur `main` corrige les replays des sets et laisse les
  matchs en ligne survivre aux coupures courtes (`e90c4a0`) : fusion
  `777d5df` (un conflit d'en-tête dans `host_overlay.h`, les deux ajouts
  gardés), passée dans #171 (`1745d69`), sans push forcé.
- **2026-12-13** — Leur `main` passe en 1.2.9 et redessine le launcher et
  les pages en ligne (`5152427`) : fusion `0f79f55` (conflits dans
  `main.cpp` et `package_build.py`, zone sûre reportée sur le nouveau
  dessin, `fonts.button` remplacée), passée dans #171 (`3684c64`). Puis
  les logos des saisons et les icônes nettes du launcher (`2e5167c`) :
  fusion `60192c7` (conflit dans `package_build.py` : les logos dans
  `common_files`), passée dans #171 (`48479b1`). Le test `draft_card`
  échoue sans FreeType : correctif sur `fix-draft-card-test`, pour une pull
  request à part, ouverte (#250). L'`ios.yml` d'`ios-port` ne se lance plus
  (chaque mise à jour de ce document le relançait). Revue complète du
  portage : textes de l'éditeur de disposition dans `launcher.json`, bouton
  en double de la page Extras retiré, commentaires périmés, `config.h`
  ramené au plus près du leur (`afb0a97`) ; ce document remis en cohérence.
- **2026-12-14** — Leur `main` fait jouer les manettes d'un adaptateur
  GameCube une fois choisies, compte les manettes du départ par sorte, et
  corrige la souris et le jeu en ligne (`5e9453f`) : fusion `4e5e9a7`, sept
  conflits (`config.*`, `desktop_wpad.*`, `hardware_owner.cpp`, guides),
  passée dans #171 (`5dc3558`). Synchroniser leur `main` seulement quand
  #171 a un conflit, à une version, ou à la demande du mainteneur, plus à
  chaque commit. Le propriétaire supprime l'archive de l'ancien
  historique et les branches des pull requests 2 à 9.
- **2026-12-15** — Leur `main` remplace les interrupteurs du launcher par
  des cases à cocher, précharge toujours les packs de textures, rouvre le
  launcher après une partie par défaut et laisse le jeu tourner pendant la
  recherche de manettes (`ca5088f`) : un conflit (`reopen_after_game`, leur
  `true` gardé avec la note iOS) ; `Toggle` supprimé chez eux, l'éditeur de
  disposition prend `Checkbox` (vu seulement en compilant `main.cpp` en mode
  iOS). Fusion `1cea7fe`, passée dans #171 (`f6e4b8b`).
- **2026-12-20** — Leur 1.2.9 sort sur `stable` ; leur `main` passe en
  1.2.10 (groupes de deux, Ranked Rushes, liste d'amis, tutoriel en site
  web, langue des menus dans le jeu) : quatre conflits (`README.md`,
  `recharged.ini.example`, `original_game.cpp`, `package_build.py`). Fusion
  `72af1c6`, passée dans #171 (`57b779d`).
- **2026-12-21** — Leur 1.2.10 sort sur `stable` (`16f5ff4`, le contenu de
  leur `main` `b7b62bd`) : le tutoriel devient un manuel, la page Play a
  deux cases (Quick guide, Manual) qui s'allument au lieu d'une infobulle,
  la draft d'un groupe de deux montre les deux équipes. Une version, donc
  synchronisée (leur `main` `343bae4`, un README de plus) : pas de conflit.
  Fusion `584a2b4`, passée dans #171 (`2e2b706`) ; description et
  commentaire de #171 mis à jour (§ 9.1).
- **2026-12-23** — Leur 1.2.11 sort (`stable` `fb62aa3`) et leur `main`
  passe en 1.2.12 (`8968428`) : matchs en direct et replays depuis le menu
  du jeu, phrases sur les manettes dans les textes. #171 en conflit, donc
  synchronisée : quatre fichiers (`match_setup.json`, `player_lineup.h`,
  `host_overlay.cpp`, `original_game.cpp`). WATCH LIVE et REPLAYS laissés de
  côté sur iOS (§ 4.5). Fusion `1a1b6d0`, puis `b5e8a85` pour #171.

## 11. Suivi des travaux

**Commits après le regroupement** (2026-11-14) :

| # | Pull request (§ 9) | Commit sur `ios-port` | Branche de la pull request |
|---|---|---|---|
| 1 | Cible iOS, paquet, CI | `e728210` | [#171](https://github.com/previouslevelgames/recharged/pull/171) : `ios-build-target`, avec les 10 commits depuis le 2026-11-29 |
| 2 | Dossiers, fenêtres, sortie | `7861656` | `ios-folders-windows` (supprimée le 2026-12-14) |
| 3 | Réseau | `15c9836` | `ios-network` (supprimée le 2026-12-14) |
| 4 | Contrôles tactiles | `5c8c3c2` | `ios-touch-controls` (supprimée le 2026-12-14) |
| 5 | Éditeur de disposition | `654e202` | `ios-layout-editor` (supprimée le 2026-12-14) |
| 6a | Import et fichiers | `bb564e4` | `ios-import-files` (supprimée le 2026-12-14) |
| 6b | Launcher tactile et guide d'accueil | `d285551` | `ios-touch-launcher` (supprimée le 2026-12-14) |
| 7 | Vibrations | `f4c126c` | `ios-vibrations` (supprimée le 2026-12-14) |
| 8 | Mises à jour sur iOS | `f0feb76` | `ios-update-notices` (supprimée le 2026-12-14) |
| 9 | Documentation | `40e5bbe` | `ios-docs` (supprimée le 2026-12-14) |
| — | Propre au fork : `ios.yml`, ce document | le dernier (change à chaque mise à jour de ce document) | jamais |

Les branches des pull requests 2 à 9 (poussées sur le fork le 2026-11-16,
comme sauvegardes) ne servaient plus depuis que les dix commits sont réunis
dans #171 (2026-11-29) : supprimées le 2026-12-14. Les dix commits restent
sur `ios-port`.

Un lot = un objectif, ses commits, la vérification faite (CI :
compilation ; appareil : essai sur l'iPhone Duo ou l'iPad) et son état.
Jusqu'à L39, les commits cités sont ceux de l'ancien historique d'`ios-port`
(réécrit le 2026-11-11, messages renommés le même jour, regroupé le
2026-11-14 ; sa branche `archive/ios-port-2026-11-14` a été supprimée le
2026-12-14 : ces identifiants ne mènent plus à rien sur GitHub, le code est
dans `ios-port`) ; depuis L40, ceux
d'`ios-1.2-test`, de `ios-build-target` ou de la branche nommée (et les
identifiants réécrits le 2026-12-11, table plus bas).

| Lot | Date | Objet | Commits | Vérification | État |
|---|---|---|---|---|---|
| L1 | 11-09 | Cible iOS dans CMake, `Info.plist`, packager, workflow ; cible de déploiement gardée hors des outils du Mac ; programme simple pour le packager ; module EU seul par défaut | `25ce29d` `0e4e72f` `ba799fa` `0086a6c` `f27bf6e` | CI : `.ipa` produit | Terminé |
| L2 | 11-09 | Fichiers de l'utilisateur dans Documents ; launcher et jeu en plein écran ; barre de mise à jour masquée | `b496c32` `fda1f34` | Appareil : app, launcher et jeu démarrent | Terminé |
| L3 | 11-09/10 | CI plus rapide : caches (sources préparées, SQLite, Cargo, ccache Objective-C/C++), un job par cœur, Xcode le plus récent, choix du runner, une file par runner | `564d56e` `0c45ed3` `a6940f4` `d94d399` | CI : ~23 → 7-10 min avec cache | Terminé |
| L4 | 11-10 | Plein écran natif : SDK iOS 27 (runner `xcode-27`), fenêtres sans bordure ; essais antérieurs retirés | `45998c4` `09f3614` `5e2344c` | Appareil : plus de cadre, écran rempli | Terminé |
| L5 | 11-09/10 | Défilement du launcher au doigt (fenêtre racine exclue) ; rythme vsync seul | `bd2b07b` `a460039` `a6940f4` | Appareil : défilement fluide | Terminé |
| L6 | 11-10 | Performances : défauts sans antialiasing, rendu à la taille de la fenêtre | `4c8b8d6` `66bdfff` | Appareil : 60 FPS, 120 FPS stable | Terminé |
| L7 | 11-10 | Contrôles tactiles : manette virtuelle, « Touch screen » comme choix de joueur, remplacement par une manette physique, pointeur au doigt, masques complets, touchers brefs, −/1/2, traces de diagnostic puis retrait | `a460039` `4c0c5a7` `d11bc4d` `c993fa8` `801f7b9` `a7db6ec` `c0cd67d` `7b8bff5` `0168fdd` `001d0ba` `9b21288` `86f05e3` | Appareil : tous les boutons et le pointeur | Terminé |
| L8 | 11-10 | Fusion de Recharged 1.1.6 | `6900d32` | CI | Terminé |
| L9 | 11-10 | Sortie du jeu : croix discrète et confirmation ; l'app se ferme (relance refusée par iOS) | `daad627` `3fe0f1f` `16314bd` `d70de62` | Appareil : Annuler et Quitter | Terminé |
| L10 | 11-10 | Autres plateformes : contrôle macOS manuel ; code partagé neutre | `a9505c1` `6456b35` `86f05e3` | CI : Linux, Steam Deck, Windows, macOS | Terminé |
| L11 | 11-10 | Launcher : réglages sans effet sur iOS masqués, textes iPhone/iPad | `b8da438` | Appareil | Terminé |
| L12 | 11-10 | Bouton HOME retiré (menu HOME non compilé à l'origine) ; « Objet » renommé « Changer » | `f3daeb1` `ba2f727` | Appareil | Terminé |
| L13 | 11-10 | Éditeur de disposition des contrôles ; tactile compilé pour iOS seulement | `2b2bf06` `7838986` `2289565` `1de337b` | Appareil : éditeur, reprise en jeu, Reset ; CI : macOS | Terminé |
| L14 | 11-10 | Opacité des contrôles ; launcher dans la zone sûre ; zone sûre dans le journal | `9d61642` | Appareil ; marges de l'iPhone Duo relevées | Terminé |
| L15 | 11-10 | Revue : formes partagées entre tactile et disposition | `7978672` | CI | Terminé |
| L16 | 11-11 | Import d'image par le sélecteur d'iOS (copie dans `Documents/game`) : en place, copie en arrière-plan, boucle d'iOS pendant le sélecteur, attente de sa présentation | `625bac3` `4715a66` `d4704f4` `da79c7f` | Appareil : import complet | Terminé |
| L17 | 11-11 | Liens vers Fichiers au format d'iOS (`shareddocuments:///var/mobile/…/`, « / » final) pour les sous-dossiers. Dossier principal de l'app : lien de dossier avec ou sans « / » final (`dd04a78`) sans effet, navigateur de documents d'iOS (`ffcd6b5`, `86413bf`) rouvert sur son dernier dossier, liste dans le launcher (`5a61338`) qui n'y emmène pas ; retenu : lien vers `recharged.ini` (`ce35205`), qui ouvre le fichier de réglages | `cd181e6` `3bc3a9a` `93d6cbb` `ffcd6b5` `86413bf` `5a61338` `dd04a78` `ce35205` | Appareil : `game`, `logs`, `texture_packs` s'ouvrent ; `recharged.ini` s'ouvre, le dossier principal non (limite d'iOS acceptée) | Terminé |
| L18 | 11-11 | Documentation publique : historique réécrit sans détails personnels, « iPhone Duo » dans les commentaires, document refondu en cahier des charges | `23770ca` `44b1cd4` `baec666` | — | Terminé |
| L19 | 11-11 | Notices de licence de chaque crate Rust dans l'app (exigence N4), comme les paquets de bureau ; nombre de crates couvertes affiché au contrôle de la CI | `21175a3` | CI : 64 crates couvertes, `.ipa` de 18,4 à 18,8 Mo | Terminé |
| L20 | 11-12 | Vibration légère à chaque appui sur un contrôle tactile (F18), puis vibrations du jeu jouées par l'iPhone avec l'écran tactile (F19) ; carte Rumble adaptée à iOS, interrupteur de l'éditeur renommé « Vibrate on press » | `6be3d5f` `478eba0` | Appareil : tap et vibrations du jeu validés, réalistes | Terminé |
| L21 | 11-12 | Disque GameCube (Super Team) : sur iOS, cocher l'option n'ouvre plus le sélecteur, seul « Choose image… » le fait | `42c58f1` | Appareil : correctif et chargement de l'image validés | Terminé |
| L22 | 11-12 | « Mouse pointer » masqué quand le joueur 1 est l'écran tactile, où il ne change rien (masqué aussi pour « Keyboard & mouse », comme à l'origine : la souris y pointe déjà) | `d0ca827` | Appareil : masqué avec Touch screen, visible avec la DualSense | Terminé |
| L23 | 11-12 | Repli sur l'écran tactile quand aucune manette configurée n'est là au lancement (au lieu du clavier et de la souris), texte du launcher adapté | `40b53c5` | Appareil : DualSense éteinte, l'écran tactile joue ; allumée, elle joue sans contrôles tactiles ; Touch screen inchangé | Terminé |
| L24 | 11-14 | Fusion de `main` du projet d'origine (1.1.7) dans `ios-port` : 3 conflits dans `src/launcher/main.cpp` (inclusions, `CurrentBuild()` déplacé dans `launcher/current_build.h` où le paquet `ios` est reporté, carte Updates réécrite et gardée masquée sur iOS) | `2704410` | CI : `.ipa` 1.1.7 ; Build binaries vert (Linux, Steam Deck, Windows, macOS) ; `ctest --preset debug` 61/61 ; appareil : la 1.1.7 tourne sur l'iPhone Duo | Terminé |
| L25 | 11-14 | Libellés des contrôles tactiles en anglais, demandé pour les pull requests : « Tacle » → « Hit », « Changer » → « Swap » (noms déjà utilisés dans `controls.touch_layout`), « Quitter le jeu ? / L'application va se fermer. » → « Quit the game? / The app will close. », Annuler / Quitter → Cancel / Quit ; éditeur du launcher et journal (« Quit: … ») | `f09c27b` | Appareil : libellés dans leurs boutons, Cancel et Quit, éditeur | Terminé |
| L26 | 11-14 | Guide d'accueil propre à iOS (`assets/launcher/welcome-ios.md`), mis par le paquet à la place du guide de bureau ; textes vérifiés contre le launcher actuel | `14af582` | Appareil : guide ouvert par l'ampoule, textes justes | Terminé |
| L27 | 11-14 | Réseau sur iOS par NSURLSession (mises à jour, joueurs en ligne, rapports de match) ; paquets `.ipa` reconnus dans les versions publiées (test) ; barre et fenêtre des mises à jour comme sur PC, avec la page de la version au lieu de l'installation ; carte Updates de la page Advanced | `383f2f8` `59c5ee7` `3042d68` | Linux : `ctest --preset debug` 61/61 ; appareil : barre des mises à jour revenue, fenêtre « UPDATE AVAILABLE / Version 1.1.8 » avec la version de test du fork, Open release page ouvre sa page (version et étiquette supprimées ensuite) | Terminé |
| L28 | 11-14 | Contrôles tactiles hors de l'encoche : placés entre les marges latérales de la zone sûre, dans le jeu et dans l'éditeur | `d8f552d` | Appareil : iPhone 14 Plus, plus rien sous l'encoche ; iPhone Duo inchangé | Terminé |
| L29 | 11-14 | Joueurs en ligne et rapports de match : `http` vers le serveur en ligne autorisé (App Transport Security, `NSAllowsArbitraryLoads`) | `4aea56c` | Appareil : compteur de joueurs affiché (iPhone Duo, iPhone 14 Plus) | Terminé |
| L30 | 11-14 | Textes du launcher adaptés à iOS : Tap, this device, Miis sans Dolphin, langue, image manquante, page Display (écran entier), niveaux sonores, packs de textures (zone de dépôt masquée, ajout par Open et Fichiers) ; textes de bureau inchangés | `7bae7f5` `e534379` | Local : launcher compilé en mode iOS et Linux, `ctest` 61/61 ; appareil : Display (écran entier), Play, Sidekicks, Match rules, Miis, Game, Gameplay (pas de zone de dépôt, Open ouvre le dossier) | Terminé |
| L31 | 11-14 | Rumble arrêté quand les contrôles tactiles se masquent : une manette connectée pendant une vibration la laissait tourner en boucle dans l'iPhone | `d136136` | Appareil : DualSense connectée pendant une vibration, l'iPhone s'arrête de vibrer | Terminé |
| L32 | 11-14 | Historique regroupé : un commit par pull request prévue, plus le commit propre au fork ; ancien historique gardé sur une branche | voir le tableau ci-dessus | Arbre final identique à `d136136` (sauf la phrase des Miis du guide d'accueil et les corrections de la revue) ; chaque commit compile (iOS et Linux), `ctest` 61/61 | Terminé |
| L33 | 11-14 | Jeu en ligne sur iOS (réseau du jeu, sans changement de code) | — | Appareil : partie en ligne iPhone Duo contre Mac | Terminé |
| L34 | 11-14 | Revue du portage : `IOS_PORT.md` retiré de l'app et des commentaires du code ; commentaire des libellés et indentation dans `touch_controls.cpp` ; identifiant d'app neutre noté pour la pull request 1 | commits 1, 4 et 6a du regroupement | Chaque commit compile (iOS et Linux), `ctest` ; CI iOS et Build binaries verts sur le dernier | Terminé |
| L35 | 11-14 | Pull request 1 : `cmake/Platform.cmake` (un seul test de système) ; `common_files()` partagé par `package_build.py` et `package_ios.py` ; job iOS dans `build.yml`, non bloquant, `.ipa` en artefact (joint aux versions par `ios-attach`, L36) ; identifiant d'app neutre par défaut, celui du fork passé par `ios.yml` | commit 1 (`e728210`) et commit du fork | Local : `test_package_build.py` (29 tests), build Linux et `ctest` à chaque commit ; CI à `34f5891` : `ios.yml` (identifiant du fork gardé) et Build binaries, tous les jobs verts, `ios-arm64` en 11 min 30 avec le cache de `ios.yml` | Terminé |
| L36 | 11-14 | `.ipa` de `build.yml` en artefact sans zip, et job `ios-attach` (option B) : l'`.ipa` et sa ligne de `SHA256SUMS` rejoignent la version en brouillon ou le build de test, sans que rien ne l'attende | commit 1 | Local : YAML lu, logique de l'étiquette et de `SHA256SUMS` essayée ; CI : pull request de test n° 1 du fork vers `stable` à `cb18946` : Build binaries vert, `test-build` puis `ios-attach` ; `.ipa` (25,1 Mo, quatre modules) et sa ligne de `SHA256SUMS` dans la préversion `test-pr1-cb18946b4175`, somme égale à celle de l'artefact. Le cas `release` (push sur `stable`) suit le même chemin, avec l'étiquette `v<version>` | Terminé |
| L37 | 11-14 | Pull request de test fermée sans fusion ; nettoyage de son build de test non lancé (dernier commit en `[skip ci]`), fait à la main ; règles du § 2 : plus de `[skip ci]`, ce document fondu dans le commit du fork, 10 pull requests = 10 commits | commit du fork | Fork : aucune préversion ni étiquette `test-pr…` ; historique `main` + 9 commits + commit du fork | Terminé |
| L38 | 11-15 | Message du commit 4 sans « with tests ». Pull request 9 : `docs/IOS.md` et renvois dans `INSTALL.md`, `README.md`, `FEATURES.md`, `SETTINGS.md`, `TROUBLESHOOTING.md`, clés iOS dans `recharged.ini.example`, la page dans chaque paquet ; branches locales des pull requests 2 à 9 | `40e5bbe` | Local : `test_package_build.py` (29), build Linux et `ctest` 61/61 ; la 3 seule sur le commit 1 : build Linux, `ctest`, `http_client.cpp` en mode iOS | Terminé |
| L39 | 11-29 | Une seule pull request : #171 reçoit les 10 commits (`ios-build-target` = `ios-port` sans le commit du fork) ; titre et description changés par le propriétaire ; branches 2 à 9 gardées en réserve | `40e5bbe` | Fork : `ios-build-target` à `40e5bbe`, 10 commits, aucun fichier propre au fork | Terminé |
| L40 | 12-07 | Fusion de leur `main` 1.2.5 (`0a6905f`) dans la branche de #171, étape 1 du plan du § 8 : 21 conflits résolus, iOS reporté sur le nouveau launcher, 13 textes iOS, Switch ajoutée au test de système partagé | `a1a7f84` (`ios-1.2-test`) | Local : build Linux, `ctest` 99/99, `test_package_build.py` 35 ; iOS : deux erreurs prévues pour l'étape 2 | Terminé |
| L41 | 12-07 | Étape 2 : le tactile dans le rôle du clavier et de la souris de leur système de joueurs (manette virtuelle lue par la Wiimote clavier-souris, disposition Classic, contrôles visibles tant qu'elle joue) ; défaut iOS `gamepad1`, ancien `touch` lu comme `gamepad1` ; carte Touch controls ; docs | `5465a39` (`ios-1.2-test`) | Local : build Linux, `ctest` 99/99, paquet 35, fichiers touchés compilés en mode iOS, lecture de `touch` (5 cas, `config.cpp` en mode iOS) ; appareil : à faire (étape 5) | Fait |
| L42 | 12-07 | Étape 3 : contrôle tactile HOME (Guide de la manette virtuelle, lu comme HOME par la Wiimote clavier-souris) qui ouvre le Recharged Game Menu ; en haut à gauche près de la croix, dans l'éditeur ; `docs/IOS.md`, guide d'accueil | `81171b8` (`ios-1.2-test`) | Local : build Linux, `ctest` 99/99, paquet 35, fichiers touchés compilés en mode iOS, disposition essayée à part (6 formats d'écran) ; appareil : à faire (étape 5) | Fait |
| L43 | 12-07 | Étape 5 : `ios.yml` du fork sur `ios-1.2-test` (déclencheurs `ios-port` et `ios-1.2-test`), commit propre au fork à retirer avant l'étape 7 | `1713d3f` (`ios-1.2-test`) | CI : premiers runs sans machine (§ 5) ; `.ipa` de `482dc28` à 20 h (31 min, sans cache) | Fait |
| L44 | 12-07 | Leur `main` fusionnée deux fois : noms des touches selon le clavier (#225), aller-retour réseau (#226), sets (#230), puis « stats first » (#227) ; sans conflit | `d01c03e` `664c539` (`ios-1.2-test`) | Local : build Linux, `ctest` 100/100, paquet 35, fichiers touchés en mode iOS | Terminé |
| L45 | 12-07 | Étape 6 : `ID_ios` à la place de `ID` sur iOS (`texts.cpp`, `check_texts.py`, guide des traducteurs), 40 variantes, 6 blocs `#if` et les macros retirés ; Game Menu sur iOS (Fullscreen, cadence en arrière-plan, KEYS, note Bluetooth, « HOME » seul) ; launcher (Hotkeys, import de profils, HOME des Match rules) ; guide d'accueil iOS et `docs/IOS.md` sur les pages de la 1.2 | `482dc28` (`ios-1.2-test`) | Local : build Linux, `ctest` 100/100, `check_texts`, paquet ; `texts.cpp`, `main.cpp`, `rui_pages.cpp`, `original_game.cpp` en mode iOS et Linux ; mécanisme essayé à part (iOS et Linux, traductions, `_ios` vide) ; appareil : launcher bon | Fait |
| L46 | 12-08 | Leur 1.2.6 (`stable`) et leur `main` 1.2.7 (`b250d15`) fusionnées : rangs et titres mariostrikers.gg, photos Discord dans RANKED ; un conflit (`package_build.py` : icônes de rang dans `common_files`) | `1f62dc9` (`ios-1.2-test`) | Local : build Linux, `ctest` 104/104, `check_texts`, paquet ; fichiers touchés et nouveaux fichiers d'interface en mode iOS ; CI : `.ipa` à la 4e tentative (17 min) ; appareil : HOME, croix, textes | Terminé |
| L47 | 12-08 | Le Game Menu au doigt : toucher = clic, A/B/croix/stick vers le menu, stick limité au stick tant que le menu est ouvert | `d6c9665` (`ios-1.2-test`) | Local : `touch_controls.cpp` et `original_game.cpp` en mode iOS, build Linux, `ctest` 104/104 ; CI : `.ipa` (10 min) ; appareil : iPhone Duo, tout le Game Menu, QUIT RECHARGED, DualSense | Terminé |
| L48 | 12-09 | Leur 1.2.7 et leur `main` 1.2.8 (`3784377`) fusionnées : réglages des manettes seulement dans le jeu, adaptateurs GameCube (libusb), traduction allemande, Deko3D sur Switch ; 8 conflits (`main.cpp` refait sur le leur avec le diff du portage, 41 hunks sur 47 appliqués, les autres à la main ou abandonnés avec la carte Players ; `settings.json` refait sur le leur avec nos ajouts encore utiles) ; page Controls iOS = carte Touch controls | `7f592c0` (`ios-1.2-test`) | Local : build Linux (`ninja -k 0`, seule leur cible `game_tweaks_tests` échoue, § 5), `ctest` 105/105, `check_texts`, paquet ; `main.cpp`, `rui_pages.cpp`, `original_game.cpp` en mode iOS et Linux ; CI : `.ipa` en cours | Fait |
| L49 | 12-09 | Étape 7 préparée : `ios-build-target` = `ios-1.2-test` + retrait d'`ios.yml` ; textes de #171 (§ 9.1) | `ceb3b51` | Avance rapide depuis `40e5bbe` ; seul fichier propre au fork : `ios.yml` | Terminé |
| L50 | 12-10 | Build binaries de la 1.2.8 (lancé par le propriétaire, puis par l'API) ; leur `main` du jour fusionnée (publication de la 1.2.8, tests recompilés) ; essai `xcode-27` du propriétaire retiré | `1cf8cde` (`ios-1.2-test`) | Local : build Linux complet, `ctest` 105/105 ; CI : Linux, Steam Deck, Windows, Switch, iOS (quatre modules) verts ; macOS arm64 vert à `1cf8cde`, x86_64 à `204eec7` | Terminé |
| L51 | 12-10 | #171 mise à jour : `ios-build-target` poussée (avance rapide depuis `40e5bbe`) ; description refaite sur le plan d'origine (dix commits, « Since 1.2 », essais) | `ceb3b51` | Page de #171 : 22 commits, description en place | Terminé |
| L52 | 12-11 | Réécriture de deux messages de fusion qui citaient leurs pull requests (#225 à #230 n'y figurent plus) : chaque commit recréé avec le même arbre, les mêmes parents (fusions), auteurs et dates ; push forcé (`--force-with-lease`) d'`ios-build-target` et d'`ios-1.2-test` | voir ci-dessous | Arbres identiques commit par commit, contenu final identique, aucun `#N` dans les 22 commits | Terminé |
| L53 | 12-11 | Leur `main` `9e84103` (hotkeys dans le jeu, plus de page Controls dans le launcher) fusionnée : carte Touch controls sur la page Game (`launcher.game.touch.*`), ligne HOTKEYS du jeu masquée sur iOS, guides iOS ; passée dans #171 par une fusion ; commentaire de #171 posté (étape 7 faite) | `e635675` (`ios-1.2-test`), `e2a3642` (#171) | Local : build Linux, `ctest` 105/105, `check_texts`, paquet ; `main.cpp`, `rui_pages.cpp`, `original_game.cpp` en mode iOS et Linux ; CI : `.ipa` (iOS build), Build binaries vert sauf macOS (pas de machine) | Fait |
| L54 | 12-12 | Leur `main` `e90c4a0` (replays des sets joués comme ils l'ont été, matchs en ligne qui survivent aux coupures courtes) fusionnée : conflit dans `host_overlay.h` (`SetTouchControls` et la durée des messages, les deux gardés), aucun texte iOS nouveau ; passée dans #171 par une fusion | `777d5df` (`ios-1.2-test`), `1745d69` (#171) | Local : build Linux, `ctest` 105/105, `check_texts`, paquet ; `original_game.cpp`, `host_overlay.cpp`, `touch_controls.cpp` en mode iOS et Linux ; CI : `.ipa` (iOS build) | Fait |
| L55 | 12-13 | Leur `main` `5152427` (1.2.9 : launcher et pages en ligne redessinés, police Liberation Sans Bold, grands drapeaux, préchargement des packs de textures) fusionnée : conflits dans `main.cpp` (barre latérale et pages dans la zone sûre, icône GitHub de la mise à jour, HOME dans Match rules) et `package_build.py` (`flags_large.png` dans `common_files`) ; l'éditeur de disposition passe de `fonts.button` (supprimée) à `fonts.title` ; passée dans #171 par une fusion | `0f79f55` (`ios-1.2-test`), `3684c64` (#171) | Local : build Linux, `ctest` 106/107 (`draft_card` de leur `main`, sans FreeType, § 5), `check_texts`, paquet ; `main.cpp`, `rui_pages.cpp`, `original_game.cpp`, `host_overlay.cpp`, `touch_controls.cpp`, `config.cpp` en mode iOS, et Linux ; CI : `.ipa` (iOS build), Build binaries tout vert | Fait |
| L56 | 12-13 | Leur `main` `2e5167c` (logos des quatre saisons du classement sur PLAY ONLINE, icônes nettes et bande « en ligne » dans le launcher) fusionnée : conflit dans `package_build.py` (`assets/seasons/*` dans `common_files`, donc aussi dans le paquet iOS) ; rien d'autre ne touche le port ; passée dans #171 par une fusion | `60192c7` (`ios-1.2-test`), `48479b1` (#171) | Local : build Linux, `ctest` 107/108 (`draft_card`, § 5), `check_texts`, paquet ; `main.cpp`, `original_game.cpp`, `rui_pages.cpp` en mode iOS et Linux | Fait |
| L57 | 12-13 | Test `draft_card` de leur `main` : il vérifiait la zone à partir de `width - 168`, alors que le code garde le nom et le drapeau avant `width - 165,5` ; avec stb_truetype (build sans l'image du jeu) le drapeau finit à `width - 168`. Le test regarde désormais à partir de `width - 165` | `c203e53` (`fix-draft-card-test`, sur leur `main` `2e5167c`) | Local : ancien et nouveau test en Debug, Release, et Release avec FreeType ; `ctest` 108/108 avec le correctif | Fait (#250 ouverte) |
| L58 | 12-13 | `ios.yml` d'`ios-port` : plus de déclenchement sur push ni pull request, à la main seulement ; chaque mise à jour de ce document (push forcé) le lançait, `paths-ignore` ne pouvant écarter `ios.yml` lui-même (§ 5) | commit du fork d'`ios-port` | YAML lu (seul `workflow_dispatch`) ; aucun run attendu au push | Fait |
| L59 | 12-13 | Revue complète du portage : textes de l'éditeur de disposition et note « Put your files… » dans `launcher.json` (`launcher.game.touch.editor.*`, `launcher.notices.files_app`) ; page Extras : « Open in Files » retiré sur iOS (doublon de « Open »), texte `open_in_files` des réglages retiré ; `config.h` : seule l'antialiasing a une branche iOS ; commentaires périmés (`touch_controls.cpp`, `touch_layout.h`, `Info-iOS.plist.in`) ; `assets/lang/README.md` (ce qui s'affiche sans `_ios` traduit) ; `package_ios.py` (SideStore, Apple Account). Laissés : boîte « Quit the game? » en anglais (police ASCII), quatre fonctions de l'amont inutilisées sur iOS (`WindowSizeControl`, `FullscreenResolutionControl`, `DisplayChoice`, `PackDropZone` : les entourer de `#if` ajouterait du bruit dans leur code), déclencheurs `ios-port` et `pull_request` de l'`ios.yml` d'`ios-1.2-test` (le changer ferait un conflit à chaque fusion dans `ios-build-target`). Ce document remis en cohérence | `afb0a97` (`ios-1.2-test`), `0729754` (#171) | Local : build Linux, `ctest` 107/108 (`draft_card`, #250), `check_texts`, paquet, `Info-iOS.plist.in` lu ; `main.cpp`, `touch_controls.cpp`, `config.cpp`, `original_game.cpp` en mode iOS et Linux, sans avertissement d'inutilisé nouveau | Fait |
| L60 | 12-14 | Leur `main` `5e9453f` (manettes d'un adaptateur GameCube qui jouent une fois choisies, `gamecube1-4` ; manettes du départ comptées par sorte, `FindConnectedPads` ; souris du joueur 1 à côté d'autres manettes ; jeu en ligne malgré un redémarrage du serveur ; ACCEPT des deux joueurs) fusionnée : sept conflits, résolus en gardant les leurs et les ajouts iOS (`touch_id` à côté de `gamecube_channels`, la manette tactile hors du compte de `FindConnectedPads` et connue de la liste des manettes, ancien `touch` lu à côté des `gamecube`, clés tactiles et commentaire de la souris dans `recharged.ini.example`, phrase GameCube et puce tactile dans `FEATURES.md`) ; passée dans #171 par une fusion | `4e5e9a7` (`ios-1.2-test`), `5dc3558` (#171) | Local : build Linux, `ctest` 109/110 (`draft_card`, #250), `check_texts`, paquet ; `main.cpp`, `hardware_owner.cpp`, `desktop_wpad.cpp`, `config.cpp`, `original_game.cpp`, `touch_controls.cpp`, `host_overlay.cpp`, `rui_pages.cpp` en mode iOS et Linux | Fait |
| L61 | 12-15 | Leur `main` `ca5088f` (cases à cocher à la place des interrupteurs du launcher ; packs de textures toujours préchargés, réglage `mods.preload_textures` retiré ; `reopen_after_game` à `true` par défaut ; recherche de manettes de SDL sur un fil à part, Windows seulement, `controller_updates.cpp`) fusionnée : conflit dans `config.h` (leur `true`, note iOS gardée : sans effet sur iOS) ; l'éditeur de disposition passe de `Toggle` (supprimé) à `Checkbox` (`kCheckbox`, centré sur sa ligne) ; passée dans #171 par une fusion | `1cea7fe` (`ios-1.2-test`), `f6e4b8b` (#171) | Local : build Linux, `ctest` 111/112 (`draft_card`, #250), `check_texts`, paquet ; `main.cpp`, `controller_updates.cpp`, `hardware_owner.cpp`, `desktop_wpad.cpp`, `wpad_sdl.cpp`, `wiimote_hid.cpp`, `config.cpp`, `original_game.cpp`, `texture_pack_loading.cpp`, `touch_controls.cpp`, `rui_pages.cpp` en mode iOS et Linux | Fait |
| L62 | 12-20 | Leur 1.2.9 sortie et leur `main` `6a2e5dc` (1.2.10 : groupes de deux, invité sur le même appareil, coopération contre l'ordinateur, Ranked Rushes, liste d'amis, tutoriel publié en site web, langue des menus dans le jeu) fusionnée : quatre conflits, résolus en gardant les leurs et les ajouts iOS (nouvelle introduction du README avec iPhone et iPad, ligne du guide iPhone et iPad remise dans son tableau ; clés tactiles et nouveau commentaire de la souris dans `recharged.ini.example` ; contrôles tactiles confiés à l'overlay après leur nouveau bloc `if(nativeSend)` d'`original_game.cpp` ; logos des Ranked Rushes `assets/rushes` dans `common_files`) ; trois textes `_ios` (« this device ») pour les invités d'un groupe (`menus.party.guest_about`, `guest_status`, `how_to`) ; passée dans #171 par une fusion | `72af1c6` (`ios-1.2-test`), `57b779d` (#171) | Local : build Linux, `ctest` 112/114 (`draft_card`, #250 ; `source_preparation` instable, passe seul), `check_texts`, paquet ; les neuf fichiers à code iOS qu'ils ont changés et `touch_controls.cpp` en mode iOS et Linux | Fait |
| L63 | 12-21 | Leur 1.2.10 sortie (`stable` `16f5ff4`) et leur `main` `343bae4` (manuel à la place du tutoriel, cases Quick guide et Manual de la page Play qui s'allument au survol ou au toucher, draft d'un groupe de deux avec les deux équipes, invitations entre amis Discord, journal du rollback) fusionnée : pas de conflit, rien d'iOS à adapter (aucun texte `_ios` ne visait l'ancienne case du tutoriel) ; passée dans #171 par une fusion | `584a2b4` (`ios-1.2-test`), `2e2b706` (#171) | Local : build Linux, `ctest` 113/114 (`draft_card` ; le correctif de #250 le fait passer sur cet arbre), `check_texts`, paquet ; `main.cpp`, `ui_kit.cpp`, `rui_kit.cpp`, `rui_pages.cpp`, `draft_card.cpp`, `original_game.cpp` et les autres fichiers changés à portée du mode iOS | Fait |
| L64 | 12-23 | Leur 1.2.11 sortie (`stable` `fb62aa3`) et leur `main` `8968428` (1.2.12 : WATCH LIVE, REPLAYS et COMMUNITY au menu principal du jeu, statistiques des replays dans le jeu, recherche des Wii Remotes du launcher sur un fil à part, page du profil, phrases sur les manettes dans les textes, L3 + R3 sur Steam Deck, F11) fusionnée : quatre conflits, résolus en gardant les leurs et les ajouts iOS (`PanelKeyLabel` donné à leur `GameMenuKeys` ; tactile à côté de leurs boutons dans l'overlay ; `discord_as` retiré comme chez eux ; `StandInName` et les gardes de `player_lineup.h` remplacées par deux textes `_ios`) ; WATCH LIVE et REPLAYS, qui ouvrent une seconde fenêtre, non créés sur iOS (`watchWindows`) ; une ligne dans `docs/IOS.md` | `1a1b6d0` (`ios-1.2-test`), `b5e8a85` (#171) | Local : build Linux, `ctest` 114/115 (`draft_card` ; le correctif de #250 le fait passer sur cet arbre), `check_texts`, paquet ; les fichiers changés à portée du mode iOS (§ 6.5) : aucune erreur | Fait |

**Identifiants réécrits le 2026-12-11** (L52 ; ce document cite déjà les
nouveaux) : `ab4710b` → `d01c03e`, `34cadd8` → `664c539`, `4aab634` →
`482dc28`, `cb9b43c` → `1f62dc9`, `ba87ccd` → `d6c9665`, `b650d2e` →
`7f592c0`, `161c69a` → `1cf8cde`, `37d16c8` → `ceb3b51`. Les runs de CI et
les `.ipa` d'avant portent les anciens.
