# Couvert et déplacement

> **Pour :** les moddeurs · **Il vous faut :** RUSE Studio 0.7.2 et un mod · **Prouvé en jeu :** l'infanterie sur un
> couvert peint est cachée ; les unités planifient leur trajet autour du terrain bloqué

Deux couches invisibles décident de la façon dont une carte se joue : le **couvert** (où les unités se cachent) et le
**déplacement** (où les unités peuvent aller).

## Couvert : faire une ville ou un bois où les unités se cachent

1. Dans la barre, cliquez sur **Couvert et mouvement** (son onglet **Couvert**). La carte devient verte là où les unités sont cachées aujourd'hui (les bois et les villes de la carte).
2. Choisissez un outil :
   - **Couvert** peint du terrain où se cacher (glisser) ;
   - **Découvrir** l'enlève (glisser) : le terrain sur lequel il est passé est rayé de blanc, même là où il n'y avait
     pas de couvert à enlever ;
   - **Ville** met du couvert autour de chaque bâtiment de la ville sur laquelle vous cliquez. Pointez d'abord une
     ville : un anneau apparaît sur chaque bâtiment qu'il couvrira, avec le nombre à côté du pointeur. **Taille** règle
     la distance autour de chaque bâtiment.
3. Après chaque trait, une ligne à côté du pointeur dit ce qu'il a changé pour les unités (« Couvert retiré sur
   12 000 m² », ou « Pas de couvert à retirer ici »).
4. Cochez **Couvert** en haut de la carte pour garder le vert affiché pendant que vous utilisez d'autres outils.

> [!NOTE]
> Les bâtiments et les arbres placés ne cachent pas les unités par eux-mêmes. Après avoir placé une ville, cliquez
> dessus avec **Ville**.

## Déplacement : fermer du terrain aux unités

1. Cochez **Où vont les unités** en haut de la carte :
   - **rouge** : aucune unité ne peut y aller (eau, falaises, hors de la carte) ;
   - **jaune** : infanterie seulement (bois) ;
   - **violet** : véhicules seulement.
2. Dans la barre, cliquez sur **Couvert et mouvement**, puis sur l'onglet **Mouvement**, et faites glisser :
   - **Bloquer** : aucune unité ne passe (un mur, un champ de mines, une falaise que vous avez faite) ;
   - **Bloquer l'infanterie** : les véhicules passent toujours ;
   - **Bloquer les véhicules** : l'infanterie passe toujours, comme dans un bois ;
   - **Ouvrir**, **Ouvrir à l'infanterie**, **Ouvrir aux véhicules** : laissent les unités aller sur du terrain dont la
     carte les tient à l'écart (l'inverse de Bloquer).
3. Le terrain sur lequel est passé un trait Bloquer ou Ouvrir est rayé : bleu là où les unités peuvent aller, rouge,
   jaune ou violet là où il est fermé. À côté du pointeur, chaque trait dit combien il a fermé ou ouvert, ou que rien n'a
   changé à cet endroit.

Les unités planifient leur trajet autour du terrain bloqué. Les bâtiments que vous placez bloquent aussi les unités
(voir [[Placer bâtiments et arbres|Placer-bâtiments-et-arbres]]).

**Suite :** [[Tracer des routes|Tracer-des-routes]]

## Si Tester en jeu s'arrête

- **« Le test s'est arrêté sur … erreur(s) dans vos mods » :** chaque erreur est dans la liste, avec un bouton qui la corrige quand il y en a un. Corrigez-la là, puis testez de nouveau.
- **R.U.S.E. tourne encore depuis le dernier test :** fermez le jeu et testez de nouveau. Si vous ne le voyez pas, **Dépannage** le trouve.
- **Le jeu se ferme tout seul :** annulez votre dernier changement et testez de nouveau, pour voir si c'était lui.
- **Un code d'erreur comme `BLD-218`, ou autre chose :** [[Codes d'erreur|Error-Codes]] et [[Quand quelque chose ne va pas|Quand-quelque-chose-ne-va-pas]].

---

[[Manuel de terrain|Manuel-de-terrain]] · [[English|Cover-and-Movement]]
