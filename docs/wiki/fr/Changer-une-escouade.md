# Changer une escouade

> **Pour :** les moddeurs · **Il vous faut :** RUSE Studio, un mod, et Blender (gratuit) pour changer les soldats dans
> Blender · **Durée :** quelques minutes

Donnez aux GI américains l'allure de Marines, donnez à un seul soldat une allure à lui, ou donnez à une escouade plus ou
moins de soldats. La page d'une escouade commence par ses soldats : la carte d'escouade en haut, puis une ligne pour
chaque soldat.

## 1. Votre propre escouade

Dans l'onglet **Unités**, choisissez une escouade (l'escouade de fusiliers US, par exemple). Sa carte dit de quoi elle
est faite : « 5 soldats : 4 fusiliers avec des fusils, 1 soldat au bazooka avec un bazooka ». Les escouades du jeu ne se
changent pas : cliquez sur **Nouvelle unité à partir de celle-ci…** sur la carte, donnez un nom à votre escouade et
cliquez sur **Créer**. Sa page s'ouvre sur sa carte.

## 2. Toute l'escouade dans Blender

1. Cliquez sur **Ouvrir dans Blender** sur la carte. Blender s'ouvre avec tous les soldats de l'escouade côte
   à côte. Pas encore Blender ? **Obtenir Blender (gratuit)** l'installe ; **Choisir Blender…** montre au Studio où il est.
   Seulement une partie ? Cliquez sur **Ce qui va dans Blender** à côté du bouton et décochez ce qui doit rester tel quel ; **Ramener mes changements** le laisse alors comme il était. Tout est coché au départ.
2. Changez le soldat que vous voulez : sa forme, ses couleurs, son équipement. Chaque soldat a sa propre copie de ses
   images : en peindre un ne change que lui.
3. Votre propre casque, sac ou bazooka sur un seul soldat : importez-le avec **File > Import**, posez-le sur lui, cliquez
   dessus, **Maj+clic** sur ses os, puis **Ctrl+P > With Automatic Weights**.
4. Cliquez sur **Envoyer au R.U.S.E. Studio** en haut de Blender.
5. De retour dans le Studio, le grand bouton dit maintenant **Ramener mes changements** : cliquez dessus. Chaque soldat
   reçoit seulement ce qui lui a été fait, et la carte dit qui a changé et qui non.
6. Cliquez sur **Tester en jeu** pour les voir.

Dans Blender, chaque soldat est une figure à lui : peignez un fusilier, et lui seul change.

## 3. Un seul soldat

Sous **Chaque soldat**, chaque soldat a une ligne : son image, son numéro et ce qu'il est (« Soldat 3 : Fusilier »), et
ce avec quoi il tire.

- **Importer un modèle…** lui donne un modèle depuis un fichier fait dans Blender sur les os du soldat du jeu, ou un
  modèle avec ses propres os (un cheval et son cavalier). Les autres gardent le leur.
- **Revenir à l'apparence du jeu** rend à lui seul l'apparence du jeu ; les autres soldats gardent la leur.
- **Retirer** le sort de l'escouade une fois que vous l'avez confirmé : les soldats après lui avancent d'une place, et une
  apparence à lui est gardée avec vos fichiers Blender.

## 4. Plus ou moins de soldats

Sur la carte, sous le grand bouton :

- **+1 soldat** ajoute tout de suite un fusilier, sans Blender. Il se place avant le soldat au bazooka et ressemble à la
  plupart de vos fusiliers.
- **−1 soldat** retire tout de suite le dernier fusilier. Le soldat au bazooka reste le dernier.
- **Ajouter un soldat** vous laisse choisir qui arrive : **La copie d'un soldat de cette escouade**,
  **Un soldat d'une autre unité** ou **Un fichier de modèle…**. Blender s'ouvre avec lui seul : changez-le ou non,
  cliquez sur **Envoyer au R.U.S.E. Studio**, puis sur **Ramener mes changements** dans le Studio, et il rejoint
  l'escouade avant le soldat au bazooka.

Une escouade a pour l'instant de 2 à 8 soldats, et garde un soldat pour chaque bazooka, lance-flammes ou charge que
portent ses derniers hommes. Seules les escouades que vous créez ont ces boutons : les escouades du jeu gardent leurs
soldats.

## Bon à savoir

- **Plus d'options**, sous les soldats, dit où votre mod garde le modèle de chaque soldat et vos fichiers Blender ;
  **Afficher dans le dossier** ouvre le dossier.
- Vous avez fermé Blender avant de ramener vos changements ? **Ramener mes changements** prend quand même ce que vous
  avez envoyé en dernier. Chaque coche et chaque message du grand bouton : [[Ouvrir dans Blender|Ouvrir-dans-Blender]].
- L'uniforme de l'escouade est dans **Apparence et mouvements**, à côté des valeurs : **Uniforme personnalisé** donne à
  l'escouade un uniforme à elle, que **Ouvrir dans Blender** sur la carte peint pour tous les soldats à la fois quand seule **Sa peinture** est cochée sous **Ce qui va dans Blender**. Une escouade porte
  soit vos modèles, soit un uniforme.
- Pas encore essayé en jeu : une escouade de 8 ou de 2.

Plus sur les modèles, les os et les animations : [[Importer un modèle|Importer-un-modèle]], [[Modèles et os|Modèles-et-os]]
et [[Animations des unités|Animations-des-unités]].

## Si Tester en jeu s'arrête

- **« Le test s'est arrêté sur … erreur(s) dans vos mods » :** chaque erreur est dans la liste, avec un bouton qui la corrige quand il y en a un. Corrigez-la là, puis testez de nouveau.
- **R.U.S.E. tourne encore depuis le dernier test :** fermez le jeu et testez de nouveau. Si vous ne le voyez pas, **Dépannage** le trouve.
- **Le jeu se ferme tout seul :** annulez votre dernier changement et testez de nouveau, pour voir si c'était lui.
- **Un code d'erreur comme `BLD-218`, ou autre chose :** [[Codes d'erreur|Error-Codes]] et [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]].

**Suivant :** [[Exporter et partager|Exporter-et-partager]]

---

[[Manuel de terrain|Manuel-de-terrain]] · [[English|Change-a-Squad]]
