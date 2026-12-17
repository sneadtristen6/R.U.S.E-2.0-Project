<div align="center">

# R.U.S.E. 2.0

**[Licence de RUSE Studio et de RUSE Launcher](LICENSE)**

**Construisez le champ de bataille, puis battez-vous dessus.**

[English](README.md) · **Français** · [Deutsch](README.ger.md) · [Italiano](README.ita.md) · [Español](README.spa.md) · [Polski](README.pol.md) · [Русский](README.ru.md) · [Čeština](README.cz.md) · [日本語](README.jpn.md) · [简体中文](README.sc.md) · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="Visuel de R.U.S.E. 2.0 : une carte de stratégie détaillée avec une rivière, un pont, des routes et des marqueurs d'unités" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="Télécharger RUSE Launcher"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="Télécharger RUSE Studio"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="Soutenir sur Patreon"></a>

<sub>Windows. Nécessite R.U.S.E. sur Steam. Les mods vont dans une copie séparée, jamais dans votre installation Steam.</sub>

</div>

> R.U.S.E. est un jeu développé et édité par Eugen Systems. R.U.S.E. 2.0 est un projet de fans gratuit. Il n'est ni
> fait, ni approuvé, ni soutenu par Eugen Systems. Il n'est pas lié non plus à Valve. Il vous faut votre propre copie de R.U.S.E.

> [!TIP]
> **Installer et jouer (5 minutes) :**
> 1. Ouvrez les [versions du Launcher](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe),
>    prenez la plus récente (marquée **Latest**) et, sous **Assets**, cliquez sur `RUSE-Launcher-Setup-<version>.exe`.
> 2. Lancez-le. Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires**, puis **Exécuter quand même**.
> 3. Ouvrez **RUSE Launcher** : il trouve R.U.S.E. tout seul grâce à Steam.
> 4. Choisissez une partie : **Vanilla** pour le jeu intact, **R.U.S.E. 2.0** pour le jeu avec le mode Conquête, ou un
>    ensemble de mods à vous (cochez les mods voulus dans **Tous les mods**, puis **Ajouter à un ensemble de mods**).
> 5. Appuyez sur **Jouer**.
>
> Chaque étape, et que faire si quelque chose ne va pas : **[Installer et jouer](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Installer-et-jouer)**.
> Pour créer des mods, prenez **RUSE Studio** de la même façon dans les
> [versions du Studio](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe).

## Ce qu'est R.U.S.E. 2.0

**R.U.S.E. 2.0 est une plateforme de mods gratuite, faite par des fans, pour R.U.S.E. (2010)**, le jeu de stratégie en temps réel d'Eugen Systems sur la Seconde Guerre mondiale : tout le front sur une table de carte, et des batailles gagnées autant par la ruse que par la force. Il ajoute de nouvelles cartes, de nouvelles unités, un nouveau mode de guerre et le jeu moddé en un clic, dans deux applications gratuites :

- **RUSE Launcher, pour les joueurs.** Choisissez une partie ou un ensemble de mods et appuyez sur **Jouer**. C'est tout.
- **RUSE Studio, pour les moddeurs.** Modifiez n'importe quelle unité, créez-en de nouvelles avec leurs propres modèles
  3D, construisez des cartes à partir d'une feuille blanche ou remodelez celles du jeu, puis appuyez sur **Tester en jeu**.

Les deux applications sont en **version 1.0** (Launcher 1.0.2.4, Studio 1.0.2.5). Ce n'est pas encore notre grande version complète : une grande part de
la 1.0 est du travail en coulisses, et c'est la base sur laquelle nous construisons désormais.

**RUSE Depot, notre propre gestionnaire de mods.** Chaque copie moddée est construite par RUSE Depot, le système de
mods des deux applications. Les fichiers de mod se terminent par `.rdepot`. Les anciens mods `.rmod` fonctionnent
toujours : le Launcher les refait quand vous les ajoutez, et votre propre fichier n'est jamais modifié. Si un mod
contient un changement que le gestionnaire ne peut pas faire, **Jouer** s'arrête, nomme le mod et le changement en
mots simples, et propose **Jouer sans ce mod**.

**Deux parties dans le Launcher.** **Vanilla** est le jeu intact, sans rien de nous. **R.U.S.E. 2.0** est notre vanilla
officielle : le jeu avec le mode Conquête et notre propre écran de démarrage. Vos propres ensembles de mods n'affichent
notre écran de démarrage que si vous l'activez dans les Réglages (l'engrenage, en haut à droite).

**Mode Conquête (alpha).** Un nouveau mode de guerre dans la partie R.U.S.E. 2.0. Tenez plus de zones que l'ennemi,
sur trois, pour vider ses tickets ; chaque unité perdue les vide aussi. Unités de 1945, 300 $ au départ. Pour l'instant,
il est sur une carte, BATAILLES > Face-à-Face, en un contre un, et il fonctionne en multijoueur quand tous les joueurs
ont la même version. Il est en alpha : le jeu de l'adversaire contrôlé par l'ordinateur est en cours de travail et
peut poser problème dans certaines parties (Blitzkrieg, par exemple, va vite vers les zones).

**Le fair-play intégré.** RUSE Guard, notre anti-triche : un jeu construit avec des triches ou des outils de test ne joue en multijoueur et en coopération qu'avec des joueurs qui ont la même version, et les joueurs comparent leur **Vérification multijoueur** pour savoir qu'ils ont le même jeu.

**Votre copie du jeu.** Les applications ne fonctionnent qu'avec une copie de R.U.S.E. que vous possédez, et construisent une copie moddée séparée sur votre PC. Dans certains cas, des données du jeu peuvent être modifiées, mais c'est dans votre copie du jeu : cette copie moddée. Les mods changent ses données et certains ses scripts ; nos applications ajoutent les scripts de RUSE Guard et quelques petites protections à elles ; et la partie R.U.S.E. 2.0 et quelques ensembles de mods ont aussi besoin d'un petit correctif du fichier programme de cette copie. Votre installation Steam reste telle quelle, sauf si vous demandez au Launcher ou au Studio de la restaurer depuis sa sauvegarde propre.

**Gratuit, en onze langues** (les dix du jeu, et le persan). Les applications ont leur propre licence : utilisez-les, et
créez et partagez des mods avec elles ; les applications elles-mêmes restent à nous (voir [Licence](#licence)).

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="R.U.S.E. en jeu : un char M1 Abrams de près, importé avec RUSE Studio" width="260"><br>
      <sub><b>Un char à vous.</b> Un M1 Abrams, modélisé dans un autre programme 3D, dans le jeu.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="R.U.S.E. en jeu : biplans de 14-18, bombardiers de 39-45 et jets modernes sur un même aérodrome" width="260"><br>
      <sub><b>De 14-18 à aujourd'hui.</b> Biplans, bombardiers et jets sur un même aérodrome.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="R.U.S.E. en jeu : un ancien message de RUSE Guard dans une copie construite avec des triches" width="260"><br>
      <sub><b>RUSE Guard.</b> Un ancien message : aujourd'hui, un jeu avec triches ne joue qu'avec des joueurs qui ont la même version.</sub>
    </td>
  </tr>
</table>

## Problèmes connus

- Après une partie de Conquête, un salon peut afficher le mode de guerre « undefined ». Choisissez un mode de guerre à
  la main avant de commencer, sinon la partie n'a pas d'unités.
- Le mode Conquête est en alpha : le jeu de l'ordinateur peut poser problème dans certaines parties.

## Soutenir le développement

R.U.S.E. 2.0 est mon premier projet de modding, fait sur mon temps libre. Il est gratuit et le reste pour tout le
monde. Si vous voulez soutenir mon travail et suivre les coulisses, vous pouvez donner un soutien ponctuel sur
[mon Patreon](https://www.patreon.com/SneadTristen6). C'est facultatif. Ce n'est pas un don à une association (il
n'est donc pas déductible des impôts), et il n'achète ni les applications, ni le jeu, ni aucun mod, ni aucun droit.
Rien n'est vendu.

| Option | Montant | Remerciement |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 5 $ une fois | Un petit pourboire qui aide le projet à continuer. |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 20 $ une fois | Le nom de votre choix dans la section Above & Beyond Supporters des crédits du GitHub et des mods. |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 100 $ une fois | Le nom de votre choix en premier dans la section Monumental Supporters des crédits. |

Le crédit est facultatif : après votre paiement, envoyez un message Patreon avec le nom public choisi et l'autorisation
de le publier, ou restez anonyme. Ce sont des paiements uniques sur la boutique Patreon : ils ne se renouvellent pas, et
les remboursements suivent les règles de Patreon.

## Ce que vous pouvez faire avec R.U.S.E. 2.0

### Unités

- **Modifier n'importe quelle unité :** prix, blindage, vitesse, armes et tous les autres nombres, avec Annuler, puis **Tester en jeu**.
- **Chaque indicateur et chaque nombre expliqué**, en mots simples et en unités simples (mètres, km/h, secondes). Les
  indicateurs connus pour faire planter le jeu sont bloqués, avec la correction.
- **Nouvelles unités :** partez de n'importe quelle unité et mettez-la dans le menu de construction de n'importe quelle nation.
- **Des avions dans tous les rôles**, des **véhicules de reconnaissance**, et des **armes qui frappent le sol, les avions ou les deux**.
- **Vos propres modèles 3D :** importez un modèle depuis Blender ou un autre outil 3D, repeignez une unité, donnez à
  une escouade son propre uniforme, et créez sa carte pour le menu de construction.
- **366 unités de 14-18 à aujourd'hui :** des modèles gratuits d'autres créateurs, chacun crédité, à leur taille réelle.
- **Nations, bâtiments et ce qu'ils produisent**, noms de munitions et types d'indicateurs à vous.

### Cartes

- **De nouvelles cartes** dans BATAILLES à côté de celles du jeu, à partir d'une **terre vierge ou d'une mer ouverte**.
- **Modeler le terrain :** collines, cratères, plateaux, rampes, lacs et rivières asséchées, sur lesquels les unités roulent et se battent.
- **Bâtiments, décors et arbres :** un par un, en grille, en boîte ou le long d'un chemin ; et **Importer un modèle**.
- **Map Paint :** peignez l'image du sol avec une couleur, le sol de la carte, les textures du jeu ou vos propres images.
- **Scénarios et missions :** points de départ, unités de départ et missions à vous. Le Studio montre les scripts
  d'une carte et d'une mission en texte clair, grâce à notre propre lecteur.

### Les règles du jeu

- **Règles de bataille :** argent et revenus de départ, ravitaillement, cartes de ruse, et chaque valeur des joueurs de l'ordinateur, expliquée.
- **172 règles de jeu de plus** en 16 groupes, et **chaque valeur et chaque fichier** des données du jeu, changés dans votre mod.

### Son et animation : RUSE Decoy

- **Chaque son du jeu**, écouté, rendu plus fort ou plus doux, ou remplacé ; de nouvelles musiques de bataille.
- **Animations :** changer, ralentir ou accélérer un clip, et une bibliothèque de 3 205 mouvements gratuits (la base CMU et 100STYLE, crédités).

### Pour les joueurs

- **Un clic :** choisissez une partie ou un ensemble de mods et appuyez sur **Jouer** ; le Launcher construit une copie moddée séparée et la lance.
- **R.U.S.E. 2.0 en or :** la partie R.U.S.E. 2.0 s'ouvre sur notre écran de démarrage, une scène de bataille. Vos
  propres ensembles de mods ne l'affichent que si vous l'activez dans les Réglages (l'engrenage, en haut à droite) ; Vanilla jamais.
- **Mods de la communauté :** chaque mod de notre liste est une ligne de **Tous les mods**, à cocher dans un ensemble de mods, chacun vérifié, les anciens mods `.rmod`
  refaits quand vous les ajoutez, des ordres de chargement à importer et partager, et un dépanneur.
- **Se met à jour tout seul**, en onze langues.

## Dans le jeu

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="R.U.S.E. en jeu : la liste de construction d'un aérodrome, le groupe du Me 109 avec des chasseurs de 14-18" width="260"><br>
      <sub><b>Listes de construction en groupes.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="R.U.S.E. en jeu sur Blitz : une colline montée avec les pinceaux du Studio, des unités qui la gravissent" width="260"><br>
      <sub><b>Un terrain que vous modelez.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="Écran de choix de carte de R.U.S.E. : Blank Ocean, une nouvelle carte qui commence en mer ouverte" width="260"><br>
      <sub><b>De nouvelles cartes</b>, avec leurs propres images de menu.</sub>
    </td>
  </tr>
</table>

## À venir

- **Le mode Conquête au-delà de l'alpha :** un meilleur adversaire contrôlé par l'ordinateur, plus de cartes et plus de joueurs.
- **Des villes que vous dessinez**, remplies par le Studio avec les bâtiments du jeu.
- **Un vrai lieu en carte :** l'importateur de cartes. Il construit déjà une partie d'Utah Beach en une carte qui
  s'ouvre dans le jeu, mais la plage, l'eau et le sol de près ne sont pas encore justes. Nous préférons attendre
  plutôt que sortir quelque chose à moitié fait.
- **Des montagnes générées et nos propres textures de sol en haute résolution.**

## À propos du projet

**À propos du nom :** R.U.S.E. 2.0 est un nom provisoire. Nous avons écrit par e-mail à Eugen Systems, les créateurs de
R.U.S.E., au début du projet, et n'avons pas eu de réponse. S'ils le demandent, le projet prendra un nom qui leur
convient. Idées de nom et critiques
constructives sont bienvenues dans [la discussion sur le nom](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18).

**Ce qu'il y a sur cette page.** Les téléchargements des deux applications, cette présentation en onze langues, le
[manuel (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki), le guide du format des mods, les
conditions d'utilisation et la notice de confidentialité, les crédits et les mentions des tiers. Le code des
applications n'est pas publié.

**Copies possédées seulement.** Le projet R.U.S.E. 2.0 ne prend en charge R.U.S.E. que si vous le possédez. Le jeu ne
démarre que pour un compte Steam qui le possède, et nos outils ne contournent jamais cela. Nous ne prenons pas en charge
les émulateurs Steam, les copies piratées ni rien qui permette de jouer sans posséder le jeu. Vous le possédez autrement
(une boîte d'avant Steam) ou les applications se sont trompées ? La fenêtre de l'application vous donne un code : ouvrez
un ticket sur Discord ou GitHub, et nous vous enverrons un code de déblocage.

**Envie d'aider ?** Les applications sont fermées, mais l'aide est bienvenue. Contactez sneadtristen6 sur
[Discord](https://discord.gg/h54t5baNsC) ou par e-mail (sneadtristen6@gmail.com) ; l'autorisation de travailler sur les
applications est donnée par écrit. Rapports de bugs et idées sont bienvenus à tout moment : [CONTRIBUTING.md](CONTRIBUTING.md).

**Launcher** pour les joueurs (latest: 1.0.2.4) &middot; **Studio** pour les moddeurs (latest: 1.0.2.5) &middot;
**[Manuel (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[Code de conduite](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## Pour les ayants droit

Si vous représentez Eugen Systems, ou toute autre personne dont vous pensez que ce projet touche les droits, écrivez à
sneadtristen6@gmail.com avec l'objet « Rights holder ». Nous lisons chaque message et répondons sous 7 jours. Si vous
nous demandez de changer ou de retirer quelque chose qui vous appartient, nous le ferons.

## Crédits

R.U.S.E. 2.0 est construit par sneadtristen6 et Claude, avec l'aide et le travail des personnes ci-dessous.

- **sneadtristen6 est l'esprit derrière R.U.S.E. 2.0.** Les idées sont les siennes, il décide de ce que le projet
  devient, et il joue chaque changement dans le jeu avant sa sortie. **Claude**, l'IA d'Anthropic, l'aide à
  transformer ses idées en plans et écrit le code. Ensemble, depuis septembre 2026, ils ont construit RUSE Depot, le
  mode Conquête, l'import de modèles 3D, Map Paint, les nouvelles cartes, l'éditeur de cartes, les unités, RUSE Guard,
  la vérification des copies possédées, Bug Watch et les deux applications en onze langues.
- **DomesticNukes :** RUSE Guard était son idée, et le nom est le sien ; une bonne part des tests les plus durs ; les
  bases du créateur de cartes ; et les 36 mods de la communauté de notre liste de mods pris en charge sont les siens.
- **Les créateurs des modèles des unités d'autres époques**, sous CC0 ou CC BY, chacun nommé dans le Studio, dans les
  crédits des mods et sur la [version des unités d'époque](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units).
- **(Anonyme) Oozaru :** tests et débogage des premières applications sur sa propre campagne.
- Merci aussi à tous ceux qui ont essayé les applications, envoyé des captures et signalé des bugs. Les noms des
  soutiens (Monumental Supporters, puis Above & Beyond Supporters) sont ajoutés ici quand ils choisissent un nom public.

## Questions ? Demandez à n'importe quelle IA

Tout est écrit ici en mots simples, donc n'importe quel assistant IA (ChatGPT, Claude, Gemini...) peut répondre à partir
de ces pages. Donnez-lui le lien vers **[ai/START-HERE.md](ai/START-HERE.md)** ou vers cette page. Toujours bloqué ?
Ouvrez un [ticket](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues).

## Mentions légales

- R.U.S.E. est un jeu développé et édité par Eugen Systems. R.U.S.E. 2.0 est un projet de fans gratuit, ni fait, ni
  approuvé, ni soutenu par Eugen Systems, et sans lien avec Ubisoft (l'éditeur du jeu jusqu'en 2015) ni avec Valve.
  Steam est une marque de Valve Corporation.
- Nos applications ne contiennent aucun fichier du jeu et ne fonctionnent qu'avec une copie que vous possédez.
- Jouer en ligne avec une copie moddée, surtout une construite avec des triches ou des outils de test, se fait à vos risques.
- Conditions d'utilisation et confidentialité : [PRIVACY.fr.md](PRIVACY.fr.md). Composants tiers et leurs licences :
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licence

RUSE Studio et RUSE Launcher sont gratuits sous leur propre licence, la R.U.S.E. 2.0 Apps Licence
([LICENSE](LICENSE), en anglais) : copyright (C) 2026 sneadtristen6, tous droits réservés. Vous pouvez télécharger et
utiliser les applications, et créer, utiliser et partager des mods, cartes et extensions faits avec elles ; ce que vous
créez vous appartient. Vous ne pouvez pas copier, remettre en ligne, modifier, démonter ou réutiliser les applications
ou leur code, ni les vendre, sauf si sneadtristen6 l'accepte par écrit. Les œuvres d'autres personnes fournies avec les
applications gardent leurs propres licences. Le texte anglais de la licence fait foi.
