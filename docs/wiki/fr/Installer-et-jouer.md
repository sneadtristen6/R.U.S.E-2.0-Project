# Installer et jouer

> **Pour :** les joueurs · **Il vous faut :** R.U.S.E. sur Steam, installé · **Durée :** 5 minutes

**En bref :** téléchargez **RUSE-Launcher-Setup** depuis la page des versions, lancez-le, ouvrez **RUSE Launcher**,
cochez les mods voulus dans **Tous les mods**, appuyez sur **Ajouter à un ensemble de mods**, puis
**Jouer**. Chaque étape ci-dessous dit exactement où cliquer.

Vous n'avez besoin que de **RUSE Launcher** pour jouer avec des mods. **RUSE Studio** sert à les créer (voir la fin de
cette page).

## Étape 1 : télécharger le Launcher

1. Ouvrez la page des [versions du Launcher](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/launcher-v1.0.2.5).
2. C'est *RUSE Launcher 1.0.2.5*, le Launcher le plus récent.
3. Descendez jusqu'à **Assets** en dessous et cliquez sur **RUSE-Launcher-Setup-1.0.2.5.exe** (le numéro de version
   change ; prenez le `.exe` qui commence par `RUSE-Launcher-Setup`). Votre navigateur le télécharge.

Les autres fichiers (`RUSE-Launcher-notes.json`, *Source code*) ne sont pas nécessaires.

## Étape 2 : l'installer

1. Ouvrez le fichier que vous avez téléchargé (en général dans votre dossier **Téléchargements**).
2. **« Windows a protégé votre ordinateur » ?** Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand
   même**. L'application est nouvelle pour la vérification de réputation de Windows.
3. Cliquez dans l'installateur. Laissez cochée la case **Garder une copie propre des fichiers de mon jeu** : les
   applications ne modifient jamais le dossier de votre jeu, sauf si vous leur demandez de le restaurer depuis cette
   copie, mais d'autres gestionnaires de mods et des modifications à la main le peuvent, et chaque jeu moddé est
   construit à partir de ces fichiers. La copie est faite au premier démarrage de l'application (quelques minutes, à peu
   près autant d'espace disque que le jeu).
4. Lancez **RUSE Launcher** (menu Démarrer, ou le raccourci du bureau). La première fois, **Choisissez votre langue** :
   l'une des onze, les dix du jeu et le persan (فارسی) ; **Langue**, en premier derrière l'engrenage en haut à droite, la change à tout moment ; chaque chemin **Réglages** ci-dessous commence à cet engrenage. Il trouve
   R.U.S.E. tout seul via Steam. S'il dit qu'il n'y arrive pas : **Réglages > Dossier du jeu > Choisir le dossier…** et
   choisissez le dossier qui contient `RUSE.exe` (en général `C:\Program Files (x86)\Steam\steamapps\common\R.U.S.E`).

> [!IMPORTANT]
> **R.U.S.E. 2.0 ne marche qu'avec une copie du jeu que vous possédez sur Steam.** Avant qu'un jeu moddé démarre, le
> Launcher et le Studio vérifient le dossier du jeu : l'inscription chez Steam de R.U.S.E. installé là, le propre
> fichier de Steam qui s'y trouve, et aucun fichier qui fasse tourner le jeu sans Steam. S'ils ne peuvent pas le
> confirmer, une fenêtre dit pourquoi et quoi faire (Jouer reste désactivé jusque-là) : voir
> [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]].

**À la première ouverture**, l'application affiche nos **conditions d'utilisation et notre avis de confidentialité** : lisez-les et cliquez sur **Accepter et continuer**. Relisez-les quand vous voulez dans **Réglages > Conditions, crédits et licences**. S'il manque **Microsoft WebView2** à Windows (la fenêtre de l'application en a besoin), il est proposé, jamais imposé : une case cochée dans l'installateur, une question Oui/Non à l'ouverture de l'application et une carte dans **Réglages**.

## Étape 3 : obtenir des mods

**Depuis notre liste (le plus simple) :** chaque mod de notre liste est une ligne de **Tous les mods**. Cochez ceux que
vous voulez et appuyez sur **Ajouter à un ensemble de mods** ; avec un de vos ensembles choisi en haut, la coche suffit
à y mettre un mod. Un mod qui n'est pas encore sur votre PC est d'abord téléchargé et vérifié par rapport à la liste.

**Depuis un fichier que quelqu'un a partagé :** cliquez sur **Ajouter un fichier de mod…** et choisissez le fichier, ou
faites-le glisser sur la fenêtre. Le Launcher accepte :
- `.rdepot` : fait avec RUSE Studio (un mod du Studio d'avant la 1.0 finit en `.rusemod` et est accepté aussi) ;
- `.rmod` : un mod plus ancien, refait dans la nouvelle forme quand vous l'ajoutez (votre fichier n'est pas modifié) ;
- `.zip` : un dossier de mod zippé.

Il vérifie d'abord le fichier : un fichier qui n'est pas un mod, ou qui contient un programme, est refusé avec la raison.

**Un ancien mod qui se présente sous forme de fichiers du jeu** (des archives `.dat` qu'on vous disait de copier dans le
dossier du jeu) : cliquez sur **Convertir un ancien mod…**, choisissez son dossier, donnez-lui un nom et cliquez sur
**Convertir et ajouter à la bibliothèque**. Le dossier de votre jeu n'est pas touché.

Un téléchargement coupé ou qui perd sa connexion est retenté une fois, et un téléchargement qui échoue n'arrête pas le reste d'une installation de plusieurs mods.

## Étape 4 : choisir à quoi jouer

1. Un **ensemble de mods**, ce sont les mods auxquels vous jouez ensemble, dans un ordre. Cliquez sur **Nouvel ensemble
   de mods…** (dans la liste en haut), cochez ses mods dans **Tous les mods** et mettez-les dans l'ordre à gauche (quand deux mods changent la même chose, celui du bas gagne).
2. Si deux mods ne peuvent pas être joués ensemble, le Launcher dit lesquels et pourquoi, avant que vous jouiez.

## Étape 5 : jouer

Choisissez votre ensemble de mods et appuyez sur **Jouer**. La première fois, le Launcher construit une copie moddée du
jeu (une minute environ) ; ensuite, seulement ce qui a changé. Puis R.U.S.E. démarre, avec vos mods.

**R.U.S.E. 2.0 en doré** est désactivé tant que vous ne l'activez pas : jusque-là votre jeu garde son propre titre et la
vidéo du logo d'Eugen. Pour l'activer, cochez **Utiliser le titre doré et l'intro de R.U.S.E. 2.0** sous **Le titre du
jeu** dans les **Réglages** (l'accord que le Launcher montre à sa première ouverture a lui aussi une case pour cela). Le
jeu s'ouvre alors sur une scène de bataille, avec ou sans mods, et son menu principal, ses menus et ses écrans de
chargement portent le titre doré. Il est fabriqué sur votre PC à partir des fichiers de votre propre jeu et d'une image fournie avec les applications, la première fois (quelques minutes, une seule fois).

**Jeu d'origine** (sans mods) est aussi notre copie : **Jouer** construit une copie simple du jeu avec RUSE Guard dedans. Pour jouer à R.U.S.E. sans nos applications, lancez-le depuis Steam.

> [!NOTE]
> Lancer R.U.S.E. depuis **Steam** lance le jeu **sans** mods, comme toujours. Pour jouer avec des mods, lancez-le avec
> **Jouer** dans le Launcher. Jouer ne modifie jamais votre installation Steam.

## Mises à jour

Le Launcher cherche une nouvelle version à chaque démarrage : cliquez sur **Mettre à jour** quand il en propose une. Si la
mise à jour échoue avec « certificate verify failed », téléchargez le dernier `RUSE-Launcher-Setup` de l'étape 1 dans
votre navigateur et lancez-le : il s'installe par-dessus l'ancien et garde vos mods.

**Mises à jour obligatoires :** une mise à jour marquée obligatoire (une mise à jour importante, comme une correction de sécurité) ne peut pas être ignorée. Une fenêtre recouvre le Launcher et la mise à jour s'installe toute seule, puis le Launcher se rouvre ; tant qu'elle n'est pas installée, **Jouer** reste désactivé. Sans Internet, la fenêtre le dit : connectez-vous et appuyez sur **Réessayer**. Le Studio fait de même, avec **Tester en jeu**.

Une mise à jour ne s'installe que si elle porte notre signature. Si le Launcher ou le Studio dit qu'une nouvelle version
n'a pas pu être confirmée, ne l'installez pas à la main, sauf si nous le disons sur notre Discord ; attendez la mise à
jour suivante.

**La recherche de mise à jour** attend que vous ayez accepté les conditions. Si un téléchargement échoue trois fois, l'application arrête d'essayer d'elle-même et renvoie à la page de la version : téléchargez-y le Setup (étape 1) et lancez-le.

**La désinstallation** demande s'il faut aussi supprimer les réglages et les données des applications (la réponse est sur Non au départ). Tant que l'autre application est encore installée, elle ne demande rien et ne supprime rien.

## Des problèmes ?

| Ce que vous voyez | Que faire |
|---|---|
| « Windows a protégé votre ordinateur » | **Informations complémentaires**, puis **Exécuter quand même** (étape 2). |
| Le Launcher ne trouve pas R.U.S.E. | **Réglages > Dossier du jeu > Choisir le dossier…**, le dossier avec `RUSE.exe`. |
| « certificate verify failed: unable to get local issuer certificate » | Prenez le Launcher 0.4.8.4 ou plus récent (étape 1) ; voir [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]]. |
| « unable to get issuer certificate » ou « this PC doesn't trust the site's security certificate » en installant des mods | Prenez le Launcher 0.4.8.9 ou plus récent (étape 1), ou téléchargez le mod dans votre navigateur et utilisez **Ajouter un fichier de mod…** ; voir [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]]. |
| Le jeu démarre sans mes mods | Lancez-le avec **Jouer** dans le Launcher, pas depuis Steam. |
| Mes amis ne peuvent pas rejoindre ma partie | Tout le monde a besoin des mêmes mods dans le même ordre : [[Jouer entre amis|Jouer-entre-amis]]. |
| « JOUER attend : ces mods exécutent des scripts dans le jeu » | Cliquez sur **Je fais confiance à ce mod** à côté de chaque mod, seulement si vous faites confiance à son auteur. |
| « Jouer s'est arrêté sur … erreur(s) dans les mods de l'ensemble » | La liste nomme le mod. Décochez-le ou mettez-le à jour, appuyez de nouveau sur **Jouer**, et prévenez son auteur. |
| Un code d'erreur, comme `PLAY-05` | [[Codes d'erreur|Error-Codes]] dit ce qu'il veut dire. |
| Autre chose | [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]], ou demandez dans les [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) ou sur le [Discord](https://discord.gg/h54t5baNsC). |

## Linux et Steam Deck (avec Proton)

Quand la propre fenêtre d'une application ne peut pas afficher ses pages (sous Proton elle reste bleue, parce que
WebView2 de Microsoft n'y démarre pas), l'application s'ouvre dans votre navigateur web à la place, et une petite fenêtre
le dit : gardez-la ouverte pendant que vous jouez, et fermez-la pour fermer l'application. Pas encore essayé sous Linux :
dites-nous comment ça se passe dans les
[Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).

## Créer des mods : RUSE Studio

1. Ouvrez la page des [versions du Studio](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/studio-v1.0.2.6). C'est
   *RUSE Studio 1.0.2.6*, le Studio le plus récent.
2. Sous **Assets**, cliquez sur **RUSE-Studio-Setup-1.0.2.6.exe** (la version la plus récente), lancez-le comme à
   l'étape 2.
3. Lancez **RUSE Studio**, puis suivez [[Votre premier mod|Votre-premier-mod]] (10 minutes).

**Suivant :** [[Jouer entre amis|Jouer-entre-amis]]

---

[[Manuel de terrain|Manuel-de-terrain]] · [[English|Install-and-Play]]
