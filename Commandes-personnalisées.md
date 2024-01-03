_Remarque_ : pour répéter la même commande, vous pouvez utiliser `*` suivi d'un nombre ; par exemple, pour envoyer 3 `right` vous pouvez écrire `right*3`.

## Touches télécommandes

Mots-clés qui simulent un appui sur une touche de la télécommande : 

- `red` : simule l'appui sur la touche <kbd>rouge</kbd> de la télécommande
- `yellow` : simule l'appui sur la touche <kbd>jaune</kbd> de la télécommande
- `blue` : simule l'appui sur la touche <kbd>bleue</kbd> de la télécommande
- `green` : simule l'appui sur la touche <kbd>verte</kbd> de la télécommande
- `up` : simule l'appui sur la touche <kbd>flèche haut</kbd> de la télécommande
- `down` : simule l'appui sur la touche <kbd>flèche bas</kbd> de la télécommande
- `left` : simule l'appui sur la touche <kbd>flèche gauche</kbd> de la télécommande
- `right` : simule l'appui sur la touche <kbd>flèche droite</kbd> de la télécommande
- `ok` : simule l'appui sur la touche <kbd>OK</kbd> de la télécommande
- `free` : simule l'appui sur la touche <kbd>Free</kbd> de la télécommande
- `mute` : simule l'appui sur la touche <kbd>muet</kbd> de la télécommande
- `play` : simule l'appui sur la touche <kbd>lecture</kbd> / <kbd>pause</kbd> de la télécommande
- `rec` : simule l'appui sur la touche <kbd>rec</kbd> de la télécommande
- `fwd` : simule l'appui sur la touche <kbd>avance rapide</kbd> de la télécommande
- `bwd` : simule l'appui sur la touche <kbd>retour rapide</kbd> de la télécommande
- `vol_inc` : simule l'appui sur la touche <kbd>volume plus</kbd> de la télécommande
- `vol_dec` : simule l'appui sur la touche <kbd>volume moins</kbd> de la télécommande
- `prgm_inc` : simule l'appui sur la touche <kbd>programme plus</kbd> de la télécommande
- `prgm_dec` : simule l'appui sur la touche <kbd>programme moins</kbd> de la télécommande
- `1` à `9` : simule l'appui sur la touche <kbd>1</kbd> à <kbd>9</kbd> de la télécommande

## Alias

Mots-clés équivalents :
 - `on` = `power` (*)
 - `off` = `power`  (*)
 - `soundUp` = `vol_inc`
 - `soundDown` = `vol_dec`
 - `programUp` = `prgm_inc`
 - `programDown` = `prgm_dec`
 - `unmute` = `mute`
 - `back` = `red`
 - `pause` = `play`

(*) si vous avez activé les [fonctionnalités avancées](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Les-fonctionnalit%C3%A9s-avanc%C3%A9es,-c'est-quoi-%3F) alors `on` va seulement allumer si la box est éteinte, et `off` va seulement éteindre si elle est allumée. 

## Raccourcis

Des mots-clés qui permettent des actions spéciales

### Accès aux menus

**ATTENTION** : ces raccourcis ne vont fonctionner sur les Freebox Devialet et One que si vous n'avez pas personnalisé votre interface des menus ou si vous avez activé les [fonctionnalités avancées](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Les-fonctionnalit%C3%A9s-avanc%C3%A9es,-c'est-quoi-%3F)

- `tv` : permet de lancer une chaine de télévision
- `home` : revient au menu principal de l'interface de la box
- `videos` : accède aux vidéos stockées sur le disque dur de la Freebox – non disponible sur la Freebox Pop
- `replay` : accède au Replay
- `netflix` : lance Netflix
- `amazon` : lance Amazon Prime
- `disney` : lance l'application Disney+ – uniquement sur la Freebox Pop
- `ocs` : permet de lancer l'application OCS – uniquement sur la Freebox Pop
- `ligue1` : lance l'application "Uber Eats Ligue 1"
- `canalseries` : lance l'application Canal+ Séries
- `youtube` : lance l'application Youtube
- `vlc` : lance l'application VLC – uniquement sur la Freebox Pop
- `nova` : lance l'application Nova – uniquement sur la Freebox Pop
- `popfiles` : lance l'application [Pop Files](https://play.google.com/store/apps/details?id=info.kodono.pop_files), et on peut passer un argument qui per met d'aller directement dans un répertoire (par exemple `popfiles /Disque Dur/Enregistrements`) – uniquement sur la Freebox Pop  
- `enregistrements` : accède aux enregistrements – pour la Freebox Pop cela ouvre les enregistrements dans OQEE
- `musiques` : accède à « Mes Musiques » – uniquement sur la Freebox Révolution/Devialet
- `photos` : accède à « Mes Photos » – uniquement sur la Freebox Révolution/Devialet
- `radios` : accède à « Radios » – uniquement sur la Freebox Révolution/Devialet
- `disques` : accède à « Mes Disques » – uniquement sur la Freebox Révolution/Devialet
- `direct` : remet le direct après qu'un programme ait été mis en pause – uniquement pour Freebox Révolution et Freebox Pop

### Commandes spéciales

#### Pour toutes les Freebox

- `waitXXXX` : enclenche une attente de XXXX millisecondes (par exemple : `wait1000` va attendre 1 seconde)
- `zappe sur ABC` ou `zappe sur la 123` : permet de zapper sur la chaine ABC ou sur la chaine dont le numéro est 123
- `info` : permet d'avoir des informations sur le programme en cours et volume (retourne une `JSON`, et le format retourné dépend du type de player)

#### Pour les Freebox Révolution, Devialet et One

- `soundLongDown` : baisse le son de 30 points (utile pour ceux qui utilisent des barres de son) (envoie la commande `vol_dec` en simulant un appui long)
- `soundLongUp` : augmente le son de 30 points (utile pour ceux qui utilisent des barres de son) (envoie la commande `vol_inc` en simulant un appui long)
- `volumeUp` : augmente le son de 20 points si la Freebox est en mode "normal" pour les options de volume, ou va utiliser un `soundLongUp` si le mode choisi pour la Freebox est "CEC" (Home Cinéma)
- `volumeDown`: baisse le son de 20 points si la Freebox est en mode "normal" pour les options de volume, ou va utiliser un `soundLongDown` si le mode choisi pour la Freebox est "CEC" (Home Cinéma)
- `upLong` : simule un appui _long_ sur la touche <kbd>flèche haut</kbd> de la télécommande
- `downLong` : simule un appui _long_ sur la touche <kbd>flèche bas</kbd> de la télécommande
- `leftLong` : simule un appui _long_ sur la touche <kbd>flèche gauche</kbd> de la télécommande
- `rightLong` : simule un appui _long_ sur la touche <kbd>flèche droite</kbd> de la télécommande

