(brouillon)

Après presqu'un an de tests, avec un certain nombre d'ajustements, et beaucoup (beaucoup) de temps passés à trifouiller les docs de Google Home et Alexa, je vous propose une nouvelle version de Assistant Cloud pour Freebox !

Voici les sujets qui vont être traités dans cette annonce : 
(sommaire à faire)

## Quelques chiffres

Près de 12 000 utilisateurs inscrits, dont moins de 650 (~5%) qui n'ont pas réussi à configurer leur Freebox (et n'ont pas demandé d'aide), et seulement 5 000 (~42%) qui sont réellement actifs et utilisent le contrôle vocal…

Près de 700 000 commandes vocales ont été reçues !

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

## Prise en charge de la Freebox Delta et One

S'il était déjà possible de piloter la Delta et la One, elles sont maintenant officiellement prises en charge ! Sur le site vous pourrez donc indiquer quel modèle de Freebox vous utilisez permettant ainsi de se déplacer dans les bons menus selon les besoins.

À ce propos, ne possédant pas de Delta ni de One, j'aurais besoin d'avoir une confirmation sur les menus de celles-ci : [voir le sujet](https://github.com/Aymkdn/assistant-freebox-cloud/issues/88).

## Prise en compte des Home Cinema en HDMI CEC

Vous pouvez indiquer si vous utilisez un Home Cinema connecté en HDMI CEC sur votre Freebox depuis votre profil. Les commandes `volumeUp` et `volumeDown` ont été créées et vont repérer les informations de votre profil et ainsi envoyer les bonnes commandes afin de monter/baisser le son.

## Prise en charge de plusieurs Freebox Player

Si vous avez plus d'une Freebox Player, vous pouvez maintenant toutes les ajouter sur le même profil plutôt que d'avoir plusieurs comptes.

## Mise à jour de l'aide

La page d'aide a été revue (pour intégrer les nouvelles fonctionnalités), tandis que le contenu a été réorganisé et enrichi de visuels.

## Intégration dans Google Home ?

Je travaille actuellement sur une [intégration directe dans Google Home](https://github.com/Aymkdn/assistant-freebox-cloud/issues/59) afin de ne plus utiliser IFTTT, cependant Google n'a pas encore diffusé toute la documentation, et les API que j'utilise ne sont pas officielles pour le moment. Il va donc falloir patienter encore quelques mois que Google rattrape son retard.

## Vérification de l'état allumé de la Freebox ?

Il est possible de [vérifier si la Freebox est allumée](https://github.com/Aymkdn/assistant-freebox-cloud/issues/70), cependant cela va obliger d'ouvrir un second port et d'intégrer le tout… Énormément de travail en perspective encore ! Si je l'ajoute, le système sera volontariste et la configuration manuelle (donc l'utilisateur choisira s'il veut avoir cette option et devra suivre un tutoriel pour l'activer).

## De nouvelles fonctionnalités ?

J'aimerais pouvoir utiliser la même fonctionnalité que l'application de Free qui permet de zapper directement sur une chaine depuis n'importe où (et le cas échéant d'allumer la Freebox), mais j'attends toujours qu'ils fournissent une documentation à ce propos… D'ailleurs, je vous invite à commenter [ce sujet du bugtracker de Free](https://dev.freebox.fr/bugs/task/28353) afin de montrer qu'on est nombreux à vouloir cette information !