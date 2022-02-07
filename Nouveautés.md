**6 février 2022**

  - Version 10
  - Prise en charge de la nouvelle version du Service Télécommande d'Android TV

**6 juillet 2021**

  - Version 8
  - Support de la Freebox Pop
  - Ajout du lancement d'applications avec Alexa

**17 janvier 2021**

  - Version 7 en ligne
  - Mise en ligne d'une nouvelle skill Alexa, baptisée "Kodono Smart Home"  
  - Mise en place des [fonctionnalités avancées](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Les-fonctionnalit%C3%A9s-avanc%C3%A9es,-c'est-quoi-%3F) pour les utilisateurs d'Alexa

**21 novembre 2020**

  - Version 6 en ligne
  - Mise en place des [fonctionnalités avancées](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Les-fonctionnalit%C3%A9s-avanc%C3%A9es,-c'est-quoi-%3F) pour les utilisateurs de Google qui sont éligibles
  - Ajout du mot-clé `amazon` maintenant que c'est disponible sur Freebox Révolution
  - L'application du Freestore permet désormais de configurer plus d'une Freebox

**11 mai 2020**
  
  - Version 3 en ligne
  - Nouveau parcours de configuration
  - Nouvelle section d'aide interactive
  - Nouvelle application sur le Freestore qui devrait être plus performante
  - Une application sur FreeboxOS est désormais installée (mais pas encore utilisée – pour préparer la v4)

**28 janvier 2020**

  - Correction de plusieurs bugs liés à iOS et la Skill Alexa
  - Correction de plusieurs bugs liés à la connexion avec Amazon et Google
  - Divers bugs corrigés qui m'ont été remontés

**25 janvier 2020**

  - Version 2 en ligne

**14 janvier 2020**

  - Nouvelle numérotation pour les chaines Canal ([source](https://www.universfreebox.com/article/53761/nouvelle-numerotation-dans-l-univers-canal-a-compter-du-14-janvier-prochain))

**5 janvier 2020**

  - Mise à jour du wiki en vue de l'arrivée de la v2 avec prise en charge d'Alexa

**2 janvier 2020**

  - Modification du chemin d'accès à `replay` pour la Révolution
  - Modification du chemin d'accès à "Mes Vidéos" (`videos`) pour la Révolution
  - Ajout du mot-clé `netflix` pour accéder à Netflix depuis la Révolution

**22 juillet 2019**

  - Renumérotation de chaines CANAL (https://www.universfreebox.com/article/50990/Nouvelle-numerotation-dans-l-univers-Canal)

**31 mars 2019** 

  - Ajout des commandes `rightLong` et `leftLong`
  - Ajout de la commande `disques` pour aller dans "Mes Disques"

**23 mars 2019**

  - Ajout de `Nickelodeon +1` (canal 156)
  - Ajout de `Télétoon +1` (canal 151)
  - Ajout de `Sky News` (canal 350)
  - Ajout de `Canal Algérie` (canal 481)
  - Ajout de `Echorouk TV`(canal 556)
  - Ajout de l'alias de chaine `La Première` (pour TF1)
  - Ajout de l'alias de chaine `Tiji et Compagnie` (pour TiJi)
  - Ajout de l'alias de chaine `Arte France` (pour `Arte`)
  - Ajout des commandes `upLong` et `downLong` (pour des appuis longs sur `up` et `down`)

**21 mars 2019**
  
  - Ajout de la chaine `Comédie` (canal 80)
  - Ajout de la chaine `Science et Vie` (canal 207)
  - Ajout de la chaine `J-One` (canal 88)
  - Ajout d'alias de chaine `Antenne 2` (pour France 2), `FR3` (pour France 3)
  - Renumérotation de toutes les chaines Canal basée sur https://alloforfait.fr/tv/canal
  - Correction d'un bug sur les commandes personnalisées (le temps d'attente était toujours le même)
  - Nouvelle possibilité de réordonner les commandes personnalisées

**19 mars 2019**

  - Ajout de l'alias de chaine `NT1` (qui zappe sur `TFX`)
  - Ajout de l'alias de chaine `la Lune` (qui zappe sur `TF1`)
  - Ajout de la chaine `BBC World News` (canal 349)
  - Ajout de la chaine `Mangas` (canal 90)
  - Ajout de la chaine `TCM` (canal 123)
  - Ajout de nouvelles commandes vocales disponibles sous **Commandes Vocales**
  - Ajout du mot clé `la chaine` dans `zappe sur la chaîne XYZ` (pour ceux qui disent ça plutôt que `zappe sur XYZ`)
  - Publication d'une nouvelle application (v4.0) dans le FreeStore pour les personnes dont le Freebox Player n'était pas trouvé

**18 mars 2019**

  - Ajout de l'alias de chaine `l'équipe` (qui zappe sur `l'équipe 21`)
  - Ajout de l'alias de chaine `planète` (qui zappe sur `Planète +`)
  - Ajout de la chaine `BeIn Sport` (canal 31)
  - Ajout de la chaine `Piwi +`
  - Ajout de l'alias de chaine `TF1 série` (qui zappe sur `TF1 Séries Films`)
  - Ajout de la chaine `NatGeo Wild` (canal 61)
  - Ajout de l'alias de chaine `sister` (qui zappe sur `6 Ter`)
  - Modification sur le `zappe` pour s'aligner au mieux avec ce que les gens disent
  - Modification du code télécommande (qui peut être de 7 chiffres et pas seulement 8)

**15 mars 2019**

 - Ajout des questions fréquentes / FAQ sur le wiki
 - Ajout de l'alias de chaine "RMC" (qui zappe sur "RMC Découverte")
 - Ajout de la prise en charge des phrases clés suivantes : 
    - `zappe sur la chaine suivante`
    - `zappe sur la chaine précédente`
    - `zappe sur la chaine XYZ` (avec XYZ un nombre)
 - Modification : si au moins 30 demandes de `soundUp`/`soundDown` est faite dans une requête, alors ils sont transformés en `soundLongUp`/ `soundLongDown`

**13 mars 2019**

- Ajout de l'alias de chaine `la Une` (qui zappe sur `TF1`)
- Ajout de l'alias de chaine `BFM` (qui zappe sur `BFM TV`)
- Ajout de la chaine `Polar +` (qui zappe sur la 55)
- Ajout de la prise en charge des nombres directs pour les chaines (`zappe sur 10` équivaut maintenant à `zappe sur la 10`)
- Ajout d'une section "Message d'erreurs" sur le profil, si jamais une commande a échoué pour une raison donnée
