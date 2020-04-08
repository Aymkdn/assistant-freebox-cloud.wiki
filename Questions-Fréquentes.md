# Page d'aide pour le contrôle de la Freebox à la voix

Des questions ?
* Posez-les **dans le tchat** sur la page https://assistant.kodono.info/freebox/
* Ou via [le forum](https://github.com/Aymkdn/assistant-freebox-cloud/issues/new) (un compte Github est nécessaire pour pouvoir poster des questions ainsi qu'un niveau minimum en anglais)
* Ou par email sur assistant@kodono.info

# Questions fréquentes

- [Cela ne marche pas : quoi faire ?](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Trouver-pourquoi-cela-ne-fonctionne-pas) 
- [La chaine XYZ n'est pas reconnue... Que faire ?](#la-chaine-xyz-nest-pas-reconnue-que-faire-)
- [J'utilise Freebox TV mais aussi les Chaines Canal, et le changement de chaine fonctionne mal](#jutilise-freebox-tv-mais-aussi-les-chaines-canal-et-le-changement-de-chaine-fonctionne-mal)
- [Je peux éteindre mais pas allumer la Freebox](#je-peux-éteindre-mais-pas-allumer-ma-freebox)
- [La Freebox 4K Mini est-elle supportée ?](#la-freebox-4k-mini-est-elle-support%C3%A9e-)
- [Pourquoi Google m'allume-t-il ma Freebox 4K Mini ?!](#pourquoi-google-mallume-t-il-ma-freebox-4k-mini-)
- [Depuis mon passage à la Fibre ça ne marche plus !](#depuis-mon-passage-%C3%A0-la-fibre-%C3%A7a-ne-marche-plus-)
- [Alexa me dit : « Je n'ai trouvé aucune skill vidéo activée qui puisse faire ce que vous voulez »](#alexa-me-dit---je-nai-trouv%C3%A9-aucune-skill-vid%C3%A9o-activ%C3%A9e-qui-puisse-faire-ce-que-vous-voulez-)

Pour le reste, **consultez le menu de droite** (ou le **menu tout en bas** si vous êtes sur mobile). 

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

## La Freebox 4K Mini est-elle supportée ?

Non, car la Freebox 4K Mini est une box Android qui est totalement différente de la Révolution, Delta et One. De fait, la solution technique utilisée pour piloter les autres box ne peut pas s'appliquer à la Mini 4K.

Cependant, comme il s'agit d'une box Android, il est possible qu'elle soit nativement pilotable un jour ou l'autre via Google et son écosystème.

## Pourquoi Google m'allume-t-il ma Freebox 4K Mini ?!

La Freebox 4K Mini est une box Android : elle est donc nativement gérée par Google. Pour que vos commandes soient gérées par Google pour votre Freebox Révolution, Delta ou One, il va falloir modifier [vos applets IFTTT](https://ifttt.com/my_applets) pour supprimer le mot-clé "Freebox" et le remplacer par le type de votre Freebox.

Par exemple, modifiez l'applet "Allume la Freebox" pour mettre à la place **"Allume la Révolution"** : 
1. Se rendre sur https://ifttt.com/my_applets
2. Chercher les applets "Allume la Freebox" :   
![Capture d'écran de la page My Applets](https://user-images.githubusercontent.com/946315/73469461-a91ab580-4386-11ea-8ff7-5e0b2ec2718c.JPG)
3. Cliquer sur le bouton "settings" en haut à droite :   
![Capture du bouton settings](https://user-images.githubusercontent.com/946315/73469522-c51e5700-4386-11ea-8ffa-53f74e676b4d.JPG)
4. Remplacer la phrase "Allume la Freebox" par "Allume la Révolution" (ou "Allume la Delta", mais pas "Allume la télé", ni "Allume la Freebox Delta") :   
![Capture](https://user-images.githubusercontent.com/946315/73469821-3f4edb80-4387-11ea-85a0-b6ce0b8a265d.JPG)
5. Cliquer sur **"Save"**

Maintenant Google devrait allumer la bonne Freebox.

## Depuis mon passage à la Fibre ça ne marche plus !

Lorsque vous passez à la Fibre, vous changez d'adresse IP. Il vous faut donc suivre cette procédure : 

(**les opérations suivantes doivent être faites depuis chez vous en étant connecté à votre réseau/wifi**)
1. Se rendre sur https://ipv4.kodono.info/ puis noter le groupe de quatre nombres séparés par des points (par exemple : 82.64.12.74)
2. Aller sur https://assistant.kodono.info/freebox/ et se connecter à son compte
3. Dans le champs **Votre adresse IPv4**, entrer l'IP fournie à l'étape 1 :    
    ![copie d'écran montrant le champs IPv4](https://user-images.githubusercontent.com/946315/73340918-e3e3f700-427b-11ea-8feb-04204ba0e5e7.JPG)
5. Une fois fait, cliquer sur **Modifier**
6. Les commandes vocales devraient de nouveau fonctionner !

## Alexa me dit : « Je n'ai trouvé aucune skill vidéo activée qui puisse faire ce que vous voulez »

Il arrive qu'Alexa ne sache pas à quel appareil elle doit parler. Dans ce cas, précisez qu'il s'agit de la Freebox. Par exemple, au lieu de dire _"Mets M6"_, dites lui _"Mets M6 sur Freebox"_.

Consultez aussi les [commandes vocales disponibles pour Alexa](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-vocales#pour-alexa).

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>