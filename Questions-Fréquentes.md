# Page d'aide pour le contrôle de la Freebox à la voix

Posez vos questions en [cliquant ici](https://github.com/Aymkdn/assistant-freebox-cloud/issues/new) (un compte Github est nécessaire pour pouvoir poster des questions ainsi qu'un niveau minimum en anglais)… Sinon, vous pouvez me contacter par email sur assistant@kodono.info

# Questions fréquentes

- [Alexa d'Amazon est-elle prise en charge ?](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Questions-Fr%C3%A9quentes#alexa-damazon-est-elle-prise-en-charge-)
- [Cela ne marche pas : quoi faire ?](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Trouver-pourquoi-cela-ne-fonctionne-pas) 
- [La chaine XYZ n'est pas reconnue... Que faire ?](#la-chaine-xyz-nest-pas-reconnue-que-faire-)
- [J'utilise Freebox TV mais aussi les Chaines Canal, et le changement de chaine fonctionne mal](#jutilise-freebox-tv-mais-aussi-les-chaines-canal-et-le-changement-de-chaine-fonctionne-mal)
- [Quelles sont les dernières nouveautés ?](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Nouveaut%C3%A9s)
- [Je peux éteindre mais pas allumer la Freebox](#je-peux-éteindre-mais-pas-allumer-ma-freebox)
- [L'application du Freestore ne fonctionne pas et me dit « Pas de token »](#lapplication-du-freestore-ne-fonctionne-pas-et-me-dit--pas-de-token-)
- [Comment configurer moi-même ma Freebox ?](#comment-configurer-moi-même-ma-freebox-)
- [Puis-je utiliser le système avec plusieurs Freebox Player ?](#puis-je-utiliser-le-système-avec-plusieurs-freebox-player--1)

## Alexa d'Amazon est-elle prise en charge ?

Pas encore, mais une version devrait sortir d'ici fin janvier 2020 (:crossed_fingers:) qui intégrera Alexa ! J'ai commencé à mettre à jour l'aide, c'est pourquoi vous pouvez tomber sur des références à Alexa.

## La chaine XYZ n'est pas reconnue... Que faire ?

Il y a plus de 150 chaines dans la base de données. J'ai délibérément importé que les plus "fréquentes", laissant les chaines un peu plus exotiques de côté. J'en rajoute régulièrement selon ce que je vois dans les logs.
Si une chaine semble manquante et que vous souhaitez qu'elle soit supportée, il suffit de m'en informer.

Si jamais votre **assistant Google** ne comprend pas quand vous dites `zappe sur ...` (et donc qu'il répond autre chose que `je zappe sur`), alors il est possible qu'il comprenne `zap` au lieu de `zappe`. Dans ce cas, [suivre ces instructions](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Ajouter-le-mot-cl%C3%A9-%60zap%60-aux-applets-IFTTT).

Si jamais vous utilisez **Alexa**, alors j'ai noté des problèmes avec les chaines suivantes : 
- CStar
- CNews
- FranceInfo

Si vous souhaitez zapper sur une de ces chaines avec Alexa, utilisez plutôt le numéro de la chaine (par exemple : `zappe sur la 27` pour FranceInfo).

## J'utilise Freebox TV mais aussi les Chaines Canal, et le changement de chaine fonctionne mal

Il faut savoir que :
 * si on se trouve dans **"Freebox TV"** sur la Freebox, le zapping a besoin d'un **"appui court"** pour changer de chaine
  * si on se trouve dans **"Les Chaines CANAL"** sur la Freebox, le zapping a besoin d'un **"appui long"** pour permettre la même chose

Donc, quand vous regardez des chaines, il faudra toujours les regarder au même endroit, c'est-à-dire soit toujours dans "Freebox TV", soit toujours dans "Les Chaines CANAL".

En sélectionnant **"Les Chaines CANAL"** sur [votre profil](https://assistant.kodono.info/freebox/), vous indiquez au système que vous souhaitez que le changement de chaine se fasse toujours par un **"appui long"**. Donc cela ne fonctionnera bien **QUE** si vous zappez à partir des "Chaines CANAL".

Prenons maintenant l'exemple d'une personne qui n'utilise "Les Chaines CANAL" que pour regarder du rugby, et qui utilise "Freebox TV" pour tout le reste. Dans ce cas, il est conseillé de tout laisser en **mode "Freebox TV"**, mais de se créer une applet personnalisée (avec [Google+IFTTT](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Cr%C3%A9er-une-applet-IFTTT-pour-Google) ou avec [Alexa+IFTTT](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Cr%C3%A9er-une-applet-IFTTT-pour-Alexa)) du genre `Zappe sur le rugby` qui ira dans "les Chaines CANAL" et utilisera l'appui long grâce à la commande spéciale `zappelong` (au lieu de `zappe`).

## Je peux éteindre mais pas allumer ma Freebox

Pour que l'allumage de la Freebox fonctionne, il faut modifier la gestion de l'énergie : 
* allumer la Freebox
* aller dans le menu **Réglages**
* aller dans **Système**
* aller dans **Gestion de l'énergie**
* Pour **Action par défaut de la touche d'extinction**, il faut choisir **Mettre en veille**.

## L'application du Freestore ne fonctionne pas et me dit « Pas de token »

J'ai besoin de ton aide pour comprendre d'où vient cette erreur ! Tu veux bien m'aider ? Alors lis ça : https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Pas-de-token

Sinon, tu dois [configurer manuellement ta Freebox](#comment-configurer-moi-même-ma-freebox-).

## Puis-je utiliser le système avec plusieurs Freebox Player ?

Oui, mais vous allez devoir faire quelques manipulations : 
* Il faut créer un compte pour chaque player sur https://assistant.kodono.info/freebox/
* Un seule compte IFTTT peut être utilisé
* Vous allez devoir doubler chaque applet, en en faisant une pour chaque player. Quelques exemples (en supposant qu'une box se trouve "dans le salon" et l'autre "dans la chambre") : 
  * Au lieu d'une seule applet `allume la Freebox`, vous devez créer une applet `allume la Freebox du salon` et une `allume la Freebox de la chambre` (il faudra bien utiliser l'URL unique qui est associée à chaque player/compte)
  * Au lieu d'une seule applet `augmente le son de la Freebox`, vous devez créer une applet `augmente le son du salon`, et une applet `augmente le son de la chambre`
  * Et la même chose pour chaque commande...

Ensuite, l'application du Freestore ne peut servir que pour la configuration d'une seule Freebox. Pour la seconde, il faudra la [configurer manuellement en suivant ces instructions](https://github.com/Aymkdn/assistant-freebox-cloud/wiki#7-comment-configurer-moi-m%C3%AAme-ma-freebox-).

## Comment configurer moi-même ma Freebox ?

**Attention**, ne pas faire cette opération si l'application du Freestore a été lancée et a fonctionné !

Dans certains cas (application du Freestore non disponible ou qui ne fonctionne pas, ou configuration particulière), il est nécessaire de manuellement configurer sa Freebox. Pour ce faire : 
1. Aller sur http://mafreebox.freebox.fr/ depuis son réseau local et se connecter (afin d'accéder à l'interface Web de la Freebox)  
2. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
3. Aller dans **Gestion des ports**
4. Cliquer sur **Ajouter une redirection**
5. Dans **IP Destination**, choisir le **Freebox Player** (en cliquant sur la flèche pour afficher les options déroulantes)
6. Dans **IP Source**, mettre **37.187.125.171**
7. Dans **Port de Début** et **Port de Fin**, mettre la même valeur (un nombre, au choix, compris entre 1200 et 65 000, et l'interface devrait indiquer si le nombre entré n'est pas possible)
8. Dans **Port de destination**, mettre **80**
9. Dans **Commentaires**, mettre "**Utilisé pour contrôler la Freebox avec un Assistant**"
10. Cliquer sur **Sauvegarder**

![Capture](https://user-images.githubusercontent.com/946315/54638629-c951c680-4a8b-11e9-8aaf-9bfdd2e00cb3.PNG)

Une fois fait, il faut me contacter par email (assistant@kodono.info) en m'indiquant votre **adresse IPv4 publique** (que vous pouvez trouver sur https://www.whatismyip.com/fr/), le **port choisi** à l'étape 7 et **l'email utilisé à l'inscription**, afin que je puisse compléter votre profil.

## Puis-je utiliser le système avec plusieurs Freebox Player ?

Oui, mais vous allez devoir faire quelques manipulations : 
* Il faut créer un compte pour chaque player sur https://assistant.kodono.info/freebox/
* Un seule compte IFTTT peut être utilisé
* Vous allez devoir doubler chaque applet, en en faisant une pour chaque player. Quelques exemples (en supposant qu'une box se trouve "dans le salon" et l'autre "dans la chambre") : 
  * Au lieu d'une seule applet `allume la Freebox`, vous devez créer une applet `allume la Freebox du salon` et une `allume la Freebox de la chambre` (il faudra bien utiliser l'URL unique qui est associée à chaque player/compte)
  * Au lieu d'une seule applet `augmente le son de la Freebox`, vous devez créer une applet `augmente le son du salon`, et une applet `augmente le son de la chambre`
  * Et la même chose pour chaque commande...

Ensuite, l'application du Freestore ne peut servir que pour la configuration d'une seule Freebox. Pour la seconde, il faudra la [configurer manuellement en suivant ces instructions](#comment-configurer-moi-même-ma-freebox-).