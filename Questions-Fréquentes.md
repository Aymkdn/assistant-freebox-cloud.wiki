# Page d'aide pour le contrôle de la Freebox à la voix

Des questions ?
* Posez-les **dans le tchat** sur la page https://assistant.kodono.info/freebox/
* Ou via [le forum](https://github.com/Aymkdn/assistant-freebox-cloud/issues/new) (un compte Github est nécessaire pour pouvoir poster des questions ainsi qu'un niveau minimum en anglais)
* Ou par email sur assistant@kodono.info

# Questions fréquentes

- [La chaine XYZ n'est pas reconnue... Que faire ?](#la-chaine-xyz-nest-pas-reconnue-que-faire-)
- [J'utilise Freebox TV mais aussi les Chaines Canal, et le changement de chaine fonctionne mal](#jutilise-freebox-tv-mais-aussi-les-chaines-canal-et-le-changement-de-chaine-fonctionne-mal)
- [Je peux éteindre mais pas allumer la Freebox](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Je-peux-%C3%A9teindre-mais-pas-allumer-ma-Freebox)
- [La Freebox 4K Mini ou Pop sont-elle supportées ?](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/%C3%89ligibilit%C3%A9)
- [Depuis mon passage à la Fibre ça ne marche plus !](#depuis-mon-passage-%C3%A0-la-fibre-%C3%A7a-ne-marche-plus-)
- [Alexa me dit : « Je n'ai trouvé aucune skill vidéo activée qui puisse faire ce que vous voulez »](#alexa-me-dit---je-nai-trouv%C3%A9-aucune-skill-vid%C3%A9o-activ%C3%A9e-qui-puisse-faire-ce-que-vous-voulez-)
- [Google me dit : « Je ne peux pas lire ce contenu sur cet appareil mais vous pouvez me demander de le faire sur l'un de vos autres appareils »](#google-me-dit---je-ne-peux-pas-lire-ce-contenu-sur-cet-appareil-mais-vous-pouvez-me-demander-de-le-faire-sur-lun-de-vos-autres-appareils-)
- [L'application Freebox Pop/Mini 4K indique « la Freebox n'a pas retourné les informations attendues »](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Questions-Fr%C3%A9quentes#lapplication-freebox-popmini-4k-indique--la-freebox-na-pas-retourn%C3%A9-les-informations-attendues-)
- [Lorsque je veux associer la skill Alexa j'ai le message : « Impossible de lier les comptes. Votre application Alexa a besoin d'une mise à jour. »](https://fr.amazonforum.com/s/feed/0D56Q0000DGVOJVSQ5) 

Pour le reste, **consultez le menu de droite** (ou le **menu tout en bas** si vous êtes sur mobile). 

## La chaine XYZ n'est pas reconnue... Que faire ?

Il y a plus de 180 chaines dans la base de données. J'ai délibérément importé que les plus "fréquentes", laissant les chaines un peu plus exotiques de côté. J'en rajoute régulièrement selon ce que je vois dans les logs.
Si une chaine semble manquante et que vous souhaitez qu'elle soit supportée, il suffit de m'en informer.

Si jamais vous utilisez **Alexa**, il est possible que certaines chaines ne soient pas bien reconnues. Dans ce cas, utilisez plutôt le numéro de la chaine (par exemple : `zappe sur la 27` pour FranceInfo).

## J'utilise Freebox TV mais aussi les Chaines Canal, et le changement de chaine fonctionne mal

Il faut savoir que :
 * si on se trouve dans **"Freebox TV"** sur la Freebox, le zapping a besoin d'un **"appui court"** pour changer de chaine
 * si on se trouve dans **"Les Chaines CANAL"** sur la Freebox, le zapping a besoin d'un **"appui long"** pour permettre la même chose

Donc, quand vous regardez des chaines, il faudra toujours les regarder au même endroit, c'est-à-dire soit toujours dans "Freebox TV", soit toujours dans "Les Chaines CANAL".

En sélectionnant **"Les Chaines CANAL"** sur [votre profil](https://assistant.kodono.info/freebox/), vous indiquez au système que vous souhaitez que le changement de chaine se fasse toujours par un **"appui long"**. Donc cela ne fonctionnera bien **QUE** si vous zappez à partir des "Chaines CANAL".

Prenons maintenant l'exemple d'une personne qui n'utilise "Les Chaines CANAL" que pour regarder du rugby, et qui utilise "Freebox TV" pour tout le reste. Dans ce cas, il est conseillé de tout laisser en **mode "Freebox TV"**, mais de se créer une applet personnalisée (avec [Google+IFTTT](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Cr%C3%A9er-une-applet-IFTTT-pour-Google) ou avec [Alexa+IFTTT](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Cr%C3%A9er-une-applet-IFTTT-pour-Alexa)) du genre `Zappe sur le rugby` qui ira dans "les Chaines CANAL" et utilisera l'appui long grâce à la commande spéciale `zappelong` (au lieu de `zappe`).

## Depuis mon passage à la Fibre ça ne marche plus !

Lorsque vous passez à la Fibre, vous changez d'adresse IP. Il vous faut donc relancer [l'application sur votre Freebox](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Lancer-l'application-du-Freestore).

## Alexa me dit : « Je n'ai trouvé aucune skill vidéo activée qui puisse faire ce que vous voulez »

Il arrive qu'Alexa ne sache pas à quel appareil elle doit parler. Dans ce cas, précisez qu'il s'agit de la Freebox. Par exemple, au lieu de dire _"Mets M6"_, dites lui _"Mets M6 sur Freebox"_.

Consultez aussi les [commandes vocales disponibles pour Alexa](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-vocales#pour-alexa).

## Google me dit : « Je ne peux pas lire ce contenu sur cet appareil mais vous pouvez me demander de le faire sur l'un de vos autres appareils »

Si cela arrive même en précisant **« sur Freebox »**, alors essayez ces conseils qui proviennent d'un agent de Google : 
1. Désactivez puis réactivez les résultats personnalisés en [suivant ce lien](https://support.google.com/googlenest/answer/7684543?hl=fr) ;
2. Ajouter la langue « Anglais (Etats-Unis) » à votre Assistant Google. Pour ce faire, appuyez sur votre compte en haut à droite, puis sur **Paramètres de l'Assistant Google**, là cherchez **Langues** puis sélectionnez la. Cette langue s'ajoutera au français ;
3. Tentez de nouveau la commande vocale après ces manipulations.

## L'application Freebox Pop/Mini 4K indique « la Freebox n'a pas retourné les informations attendues » 

Essayez les solutions suivantes :
   1. vérifiez que le disque dur de votre Freebox n'est pas plein : si c'est le cas, effacez des fichiers
   2. si non, alors vérifiez que vous autorisez les applications sur votre Freebox : https://assistant.kodono.info/freebox/doc/wiki.php?page=Autoriser-les-applications-sur-Freebox-OS
   3. si ce n'est pas ça, suivez ces instructions : https://assistant.kodono.info/freebox/doc/wiki.php?page=Autoriser-l%27acc%C3%A8s-distant
 

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>