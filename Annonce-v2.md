(brouillon)

Après presqu'un an de tests, avec un certain nombre d'ajustements, et beaucoup (beaucoup) de temps passés à trifouiller les docs de Google Home et Alexa, je vous propose une nouvelle version de Assistant Cloud pour Freebox !

Voici les sujets qui vont être traités dans cette annonce.

## Quelques chiffres

Près de 12 000 utilisateurs inscrits, dont moins de 650 (~5%) qui n'ont pas réussi à configurer leur Freebox, et seulement 5 000 (~42%) qui sont réellement actifs et utilisent le contrôle vocal…

Près de 700 000 commandes vocales ont été reçues.

## Nouveau site web

Le site https://assistant.kodono.info/freebox/ a été amélioré, notamment sur : 
* Connexion/Enregistrement simplifié : 
  * Il est maintenant possible de se connecter via Google, Amazon, ou par email (comme avant) ; si vous avez déjà un compte sur le site qui utilise le même email que votre compte Google ou Amazon, alors vous pouvez utiliser une de ces méthodes pour vous connecter
  * Fin de l'email avec un lien à cliquer pour confirmer la validitée de l'adresse : environ 0.5% des utilisateurs pour qui le lien ne fonctionnait pas
* Le guide a été entièrement revu : 
  * Il y a des vérifications au fur et à mesure des étapes pour s'assurer que tout a été respecté
  * Ajout de captures d'écran
  * Étapes plus décortiquées
* Un profil plus complet : 
  * On peut maintenant modifier soi-même son adresse IP ou le port de la Freebox
  * Accès à des étapes guidées en cas de besoin
* Modification de la personnalisation des commandes : 
  * Visuel d'une télécommande
  * Possibilité de choisir des raccourcis

## Prise en charge d'Alexa

L'assistant d'Amazon est maintenant officiellement pris en charge via une skill que j'ai créée ! Voici [la liste des commande vocales disponibles avec Alexa](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-vocales#pour-alexa)

Il est donc désormais possible de choisir soit Google, soit Alexa, soit les deux pour piloter sa Freebox.

## 