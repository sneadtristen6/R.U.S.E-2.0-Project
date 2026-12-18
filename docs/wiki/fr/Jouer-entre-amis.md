# Jouer entre amis

> **Pour :** les joueurs · **Il vous faut :** RUSE Launcher, et les mêmes mods que vos amis · **Durée :** 5 minutes

Chaque joueur a besoin des **mêmes mods dans le même ordre**, sinon les parties ne concorderont pas.

1. L'hôte choisit l'ensemble de mods et clique sur **Partager** : l'ordre de chargement de l'ensemble est copié sous
   forme de texte.
2. L'hôte envoie ce texte (Discord, messagerie...), avec les fichiers de mods qui manquent à certains.
3. Chaque ami ajoute les fichiers de mods manquants, puis clique sur **Importer un ordre de chargement…** et colle le
   texte : un nouvel ensemble de mods avec les mêmes mods dans le même ordre.
4. Tout le monde appuie sur **Jouer**, et l'hôte prépare la partie comme d'habitude.

## Vérifier que vous avez le même jeu : les codes de partie

Un **code de partie** est un code court fait à partir de votre copie moddée telle qu'elle est construite : le même
code veut dire le même jeu, parce que les copies ont le même programme du jeu et les mêmes fichiers qui décident de la
façon dont le jeu se joue. Comparez vos codes avant une partie, et vous saurez qu'elle ne se désynchronisera pas.

1. Choisissez votre ensemble de mods en haut du Launcher et cliquez sur **Vérification multijoueur**, à côté de **Jouer**.
2. « Cet ensemble n'a pas encore de code » ? Cliquez sur **Créer le code de cet ensemble**. Le Launcher construit le jeu moddé de l'ensemble sans le lancer, et montre le code sous **Votre code**. La première fois peut être longue : un anneau qui tourne, le temps écoulé et l'étape en cours montrent que le travail continue. Vous pouvez fermer la fenêtre : la construction continue, et le code est là quand vous la rouvrez. Cliquez sur **Copier** et envoyez-le à ceux avec qui vous jouez.
3. Sous **Le code de votre ami**, collez le code d'un ami dans **Collez le code d'un ami** et cliquez sur **Comparer**.
   **La réponse** dit « Même jeu : vous pouvez jouer ensemble. », ou « Pas le même jeu. » avec ce qui diffère.

Bon à savoir :

- Le code change quand ce qui décide du jeu change. Après un changement de mods, créez-le de nouveau et renvoyez-le : le Launcher ne montre aucun code pour un ensemble qui n'est pas construit tel qu'il est maintenant.
- Les mêmes mods dans un autre ordre donnent le même code quand ils font les mêmes fichiers. Les fichiers qui ne changent que l'aspect ou le son du jeu, la langue du jeu, ses manuels et l'envoi de ses rapports de plantage ne le changent pas.
- **Tout le monde a besoin du même Launcher.** Les codes faits par le Launcher 1.0.2.5 sont différents des anciens, et un ancien code ne peut pas être comparé : celui qui l'a met le Launcher à jour, clique sur **Créer le code de cet ensemble** et envoie le nouveau code.
- Un ensemble avec un mod de triche ou un outil de test ne joue en multijoueur et en coopération qu'avec des joueurs qui
  ont le même code, et quitte toute autre partie au bout de quelques secondes.
- **Encore récent :** Nous avons testé le nouveau système de mods : vous pouvez jouer à nos mods avec vos amis. Un ensemble avec un mod de triche ou un outil de test n'a été essayé que par un seul joueur, hôte contre l'ordinateur, et dans 20 parties simulées de quatre joueurs au plus. Il peut donc rester des bogues : utilisez-le à vos risques. Dites-nous sur Discord ou GitHub comment cela s'est passé : quel message de RUSE Guard vous avez vu, et si la partie a continué.
- **Vérifier chaque fichier de la copie** vérifie que votre copie moddée est exactement telle qu'elle a été construite.
- Un code est toujours celui de l'ensemble lui-même. Après un Jouer d'un autre ensemble, ou un **Tester en jeu** dans le Studio, cliquez de nouveau sur **Créer le code de cet ensemble**.
- Ce que veulent dire les lettres d'un code : [[Lire un code de Vérification multijoueur|Lire-un-code-de-partie]].
- **La vérification de RUSE Guard contre les programmes de triche connus** fonctionne dans les vraies parties multijoueur et coop. Sa liste est dans l'application : rien n'est téléchargé pour elle.
- Avant **Jouer**, la vérification des mods nomme deux mods de carte qui font une carte du même nom.

## Si vos codes ne correspondent pas, ou s'il n'y a pas de code

| Ce que vous voyez | Pourquoi | Que faire |
|---|---|---|
| « Cet ensemble n'a pas encore de code. Son code est créé en même temps que son jeu moddé. » | L'ensemble n'a jamais été construit, ou un mod, le jeu ou le Launcher a changé depuis. | Cliquez sur **Créer le code de cet ensemble**. |
| « Pas encore de code de partie : la dernière tentative de création de la copie moddée s'est arrêtée sur une erreur, il n'y a donc pas de copie » | Un mod de l'ensemble a une erreur. | Appuyez sur **Jouer** : la liste nomme le mod. Décochez-le ou mettez-le à jour, puis créez le code. |
| « Ce code pour rejoindre a été fait par une ancienne version de l'application : votre ami doit mettre l'application à jour, appuyer une fois sur Jouer et vous envoyer le nouveau code. » | Le Launcher de votre ami est plus ancien que le vôtre. | Votre ami fait la mise à jour, crée le code de nouveau et l'envoie. |
| « Ce code vient d'un Launcher plus récent. Mettez le Launcher à jour, puis réessayez. » | C'est votre Launcher qui est le plus ancien. | Mettez le vôtre à jour, puis créez votre code de nouveau. |
| « Ce code est abîmé ou coupé. Demandez à votre ami de le renvoyer. » | Il manque une partie du code. | Votre ami clique sur **Copier** et envoie le code entier en un seul message. |
| « Vous avez la version 24670294 (public) de R.U.S.E., votre ami a la version 24687178 (compat-5). Il vous faut la même. Dans Steam : clic droit sur R.U.S.E., puis Propriétés, Versions et bêtas du jeu, et choisissez tous les deux la même. » | Steam propose d'anciennes versions de R.U.S.E., et l'un de vous en a choisi une. | Choisissez la même dans Steam, laissez-le mettre à jour, puis créez les deux codes de nouveau. |
| « Ils ont r-u-s-e-reforged 1.1.0 ; vous ne l'avez pas. » | L'un de vous a un mod, ou une version d'un mod, que l'autre n'a pas. | Prenez les mêmes mods dans les mêmes versions, puis créez les deux codes de nouveau. |
| « Mêmes mods et mêmes versions, mais les fichiers des jeux diffèrent. » | Les mods sont les mêmes, mais un fichier des deux jeux ne l'est pas. | Mettez d'abord les mods dans le même ordre dans les deux ensembles et créez les deux codes de nouveau. Si ce n'est pas cela, cliquez tous les deux sur **Enregistrer ma liste de fichiers** et envoyez-vous le fichier. Puis cliquez sur **Ouvrir la liste de mon ami** : la réponse nomme les fichiers et dit que faire. |
| « Certains fichiers de R.U.S.E. ne sont pas corrects » | Un fichier du jeu n'est pas tel que Steam l'a livré. | Cliquez sur **Laisser Steam les remettre**. Quand Steam a fini, créez le code de nouveau. |

Toujours différents après cela ? Envoyez-nous les deux listes de fichiers sur Discord ou GitHub. Une liste contient les noms des fichiers du jeu avec un numéro de contrôle pour chacun, vos mods et votre code, et rien sur vous ni sur votre PC.

---

[[Manuel de terrain|Manuel-de-terrain]] · [[English|Play-With-Friends]]
