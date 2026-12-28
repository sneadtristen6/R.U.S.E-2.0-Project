# Créer une mission

> **Pour :** les moddeurs · **Il vous faut :** RUSE Studio 0.9.8.4 ou plus récent · **Durée :** 20 minutes pour une première

Une nouvelle **Opération** ou un nouveau **chapitre de campagne** que vous créez dans le Studio peut jouer sa propre
mission : ses camps, ses objectifs, ce qui se passe et quand (les événements) et ses propres mouvements de caméra. Tout se
trouve du côté **Scénario** de l'écran de la carte.

## 1. Créer la carte

1. Onglet **Cartes** : choisissez une Opération ou un chapitre de campagne dans la liste et cliquez sur **Dupliquer la
   carte**.
2. **Laquelle copier :** l'Opération ou le chapitre. **Partir de :** la carte telle qu'elle est, ou **Terrain vierge**
   (une terre plate, rien dessus : elle commence avec sa propre mission, parce que la mission copiée a besoin des éléments
   propres à la carte).
3. Donnez-lui un nom. La copie joue la mission qu'elle copie jusqu'à ce que vous lui donniez la sienne.

## 2. Passer à Scénario

Au début de la barre de l'écran de la carte, choisissez **Scénario** (à côté de **Carte**). Les éléments propres à la
carte (terrain, bâtiments, routes) s'affichent estompés et ne peuvent pas être saisis par erreur ; revenez à **Carte**
pour les changer.

## 3. Lui donner une mission

Cliquez sur **Mission**, puis sur **Lui donner sa propre mission**. Elle commence avec les **Camps** de la mission copiée
(une mission garde autant de camps humains que celle qu'elle copie).
- **Limite de temps** (en minutes, 0 pour aucune) et ce qui se passe quand elle est écoulée (défaite, victoire ou rien).
- **Comment la gagner :** tous les objectifs principaux remplis, ou seulement par la victoire d'un événement.
- **Camps :** la nation de chaque camp, sa difficulté, son argent, et si l'ordinateur le joue.
- **Mouvement de caméra d'ouverture :** un mouvement de caméra joué pendant le chargement de la mission.

## 4. Lieux, unités et groupes

- **Ajouter un repère ou une zone :** des points nommés et des zones rondes ou carrées qu'utilisent les objectifs et les
  événements.
- **Ajouter une unité :** des unités placées au début. Donnez-leur un nom de **Groupe** pour leur donner des ordres dans
  les événements ou faire de leur destruction un objectif.
- **Ajouter un départ de QG :** là où le QG d'un joueur commence (sur une carte vierge, vous les placez tous ; Tester en
  jeu attend que ce soit fait).

## 5. Objectifs

**Objectifs > Ajouter un objectif.** Chaque objectif est **principal** (il compte pour la victoire) ou un **bonus**, avec
son texte (en anglais ; les neuf autres langues derrière *Autres langues*, celles qui sont vides affichent l'anglais) et
la façon de le remplir :
- une unité du joueur atteint une **zone** (les camions et les bâtiments ne comptent pas) ;
- un **groupe** est détruit ;
- un **temps** s'est écoulé ;
- un **événement** le remplit.
Un objectif s'affiche au début, ou quand un événement l'affiche.

## 6. Événements : Quand → Faire

**Événements > Ajouter un événement.** **Quand :** au début, après un temps (qui se répète si vous voulez), quand les
unités d'un camp entrent dans une zone, quand un groupe est détruit, ou quand un objectif est rempli. **Ensuite**, ses
étapes, dans l'ordre : un message, faire venir des unités, déplacer un groupe le long de points, attaquer un autre groupe,
tenir une zone, une frappe d'artillerie, un bombardement, des parachutistes, un mouvement de caméra, donner de l'argent à
un camp, afficher ou remplir un objectif, la victoire, la défaite, attendre, ou confier un camp à l'ordinateur.

## 7. Mouvements de caméra

**Mouvements de caméra > Ajouter un mouvement de caméra**, puis cliquez des points sur la carte (la case de hauteur
règle à quelle hauteur), et un repère vers lequel elle reste tournée (**Regarder vers...**). **Le jouer ici** pour le
vérifier dans la vue. Utilisez-le comme ouverture de la mission, ou dans un événement.

## 8. La tester

La case sous les plateaux (**Avant Tester en jeu**) liste tout ce sur quoi la construction s'arrêterait. Puis **Tester en
jeu** : votre mission a sa propre entrée de menu.

## Ce qui a été vu en jeu

Vu : le propre mouvement de caméra de la mission à son ouverture, le panneau des objectifs, les objectifs par zone, par
un groupe détruit et après un temps, des unités qu'on fait venir, des déplacements, des attaques, tenir une zone, une
frappe d'artillerie, un bombardement, des événements qui se répètent, de l'argent donné, un camp confié à l'ordinateur,
la victoire dans une Opération et dans un chapitre. Pas encore essayé : les parachutistes, un mouvement de caméra lancé
par un événement, les événements sur une zone ou sur un groupe détruit, un objectif rempli par un événement, plus d'un
camp humain.

**Terrain vierge est encore buggé :** utilisez-le à vos risques, et dites-nous ce que vous trouvez.

## Si Tester en jeu s'arrête

- **« Le test s'est arrêté sur … erreur(s) dans vos mods » :** chaque erreur est dans la liste, avec un bouton qui la corrige quand il y en a un. Corrigez-la là, puis testez de nouveau.
- **R.U.S.E. tourne encore depuis le dernier test :** fermez le jeu et testez de nouveau. Si vous ne le voyez pas, **Dépannage** le trouve.
- **Le jeu se ferme tout seul :** annulez votre dernier changement et testez de nouveau, pour voir si c'était lui.
- **Un code d'erreur comme `BLD-218`, ou autre chose :** [[Codes d'erreur|Error-Codes]] et [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]].

**Suivant :** [[Modifier un scénario|Modifier-un-scénario]] · [[Exporter et partager|Exporter-et-partager]]

---

[[Manuel de terrain|Manuel-de-terrain]] · [[English|Make-a-Mission]]
