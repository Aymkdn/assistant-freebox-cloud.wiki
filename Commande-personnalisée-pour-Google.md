Voici les instructions pour créer une nouvelle commande vocale personnalisée qui sera exécutée par Google.

Exemple : on va supposer qu'on souhaite lire le dernier enregistrement avec la commande vocale : 
> « OK Google, **active** le dernier enregistrement »

(À noter que le mot-clé "active" est obligatoire dans la phrase pour déclencher l'action)

## Connecter IFTTT à Google Assistant

Il faut donc créer un compte gratuit sur [IFTTT](https://ifttt.com/).

Ensuite il faut activer Google Assistant via une astuce (pour éviter d'avoir l'erreur qui dit _"No compatible devices were found in your IFTTT account"_) :  
1. Une fois le compte IFTTT créé, aller sur https://ifttt.com/google_assistant_v2 puis choisir une applet au hasard à activer (par exemple https://ifttt.com/applets/B3UmHL82-use-your-voice-to-raise-your-android-s-ringtone-volume)
2. Cliquer sur "Connect", faire la connexion avec son compte Google, puis on termine en cliquant sur le bouton **"Save"**    
![image](https://user-images.githubusercontent.com/946315/211371898-139a1d96-223b-41a2-9015-5ff412d81b6a.png)
3. Ouvrir l'application **Google Home** sur votre téléphone   
4. Cliquer sur le bouton **"Paramètres"**    
![image](https://user-images.githubusercontent.com/946315/211372610-b7975417-9f99-4ada-9c9c-7087ccf7854b.png)
5. Aller dans **"Fonctionne avec Google"**    
![image](https://user-images.githubusercontent.com/946315/211372732-3806f5c8-47f2-46ef-88ea-234c62c09034.png)
6. Chercher **"IFTTT"** dans la liste     
![image](https://user-images.githubusercontent.com/946315/211372835-bda36397-dc0f-425a-a43b-5ebda023472a.png)
7. Se connecter au compte IFTTT
8. Cliquer sur le bouton **"Authorize"**
9. On va maintenant supprimer l'applet qu'on a activé précédemment en se rendant dans [**"My Applets"**](https://ifttt.com/my_applets)    
![image](https://user-images.githubusercontent.com/946315/211373232-0207e0f7-1c51-4d06-b462-8e46c1e7beba.png)

## Création de l'applet

1. Maintenant que notre compte est lié à Google Assistant, on peut créer une applet en se rendant sur https://ifttt.com/create
2. On va ajouter un **THIS**      
![image](https://user-images.githubusercontent.com/946315/211373519-f44155f6-9e6f-4aca-89e7-8e611e67d7f7.png)
3. On cherche le service à utiliser. Ici il s'agit de **Google Assistant** :     
![image](https://user-images.githubusercontent.com/946315/211373673-50a07cb5-bb0b-42a6-a18d-c64350ed892a.png)
4. On choisit _« Activate Scene »_ :    
![image](https://user-images.githubusercontent.com/946315/211373836-dc0e0855-4484-421e-b5bc-b61252218919.png)
5. On donne le nom de la scène ; pour notre exemple on va marquer _« le dernier enregistrement »_        
![image](https://user-images.githubusercontent.com/946315/211374142-41ec2f78-d7e7-4a63-a886-80341805a7bd.png)
6. On ajoute un **THAT**      
![image](https://user-images.githubusercontent.com/946315/211374328-914ddd90-fcfb-45d0-8b72-d782dfe97219.png)
7. On choisit le service **"Webhooks"**       
![image](https://user-images.githubusercontent.com/946315/211374508-e888d26f-6685-4251-8ea3-feef240c7e52.png)
8. Puis on choisit **"Make a web request"**
9. Il faut maintenant fournir l'URL qui va déclencher l'action… voir l'étape ci-dessous pour ça.

## Récupération de l'URL

Via le site https://assistant.kodono.info/freebox/ vous avez une section – nommée _« Pour les utilisateurs avancés, créez vos propres actions »_ – pour créer des commandes personnalisées.

Afin de lancer le dernier enregistrement de la Freebox, il faudra créer une commande qui enchaine ces actions : <kbd>enregistrements</kbd>+<kbd>ok</kbd>

La commande <kbd>enregistrements</kbd> est [un raccourci](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-personnalis%C3%A9es) qui permet d'accéder directement aux enregistrements.  
Ensuite on lance un <kbd>ok</kbd> pour lancer le premier enregistrement de la liste.

L'interface de https://assistant.kodono.info/freebox/ vous donnera une URL unique à utiliser et qui ressemblera à :   
https://assistant-api.kodono.info/fbx/OTI4OTsjwYTjZIxNDNjMw__/?c=enregistrements,ok

![image](https://user-images.githubusercontent.com/946315/211376132-082ba97f-09b3-41cb-8db1-cbe25488d5ab.png)

## Configuration de l'action

Retour sur IFTTT, là où on s'en est arrêté, afin de **renseigner l'URL** générée précédemment. Aucun autre paramètre n'a besoin d'être modifié. Cliquer ensuite sur **Create Action** :     
![Capture d'écran avec les zones importantes marquées en jaune](https://user-images.githubusercontent.com/946315/71764992-2ae60300-2eef-11ea-84a9-1cf951e07e22.JPG)

## Dernière étape

Il suffit de cliquer sur **Continue** :    
![image](https://user-images.githubusercontent.com/946315/211375387-53471205-128d-4085-bd45-b0a615247c7c.png)

Et enfin sur **Finish** :   
![image](https://user-images.githubusercontent.com/946315/211375498-d00c0078-e2b4-4655-a73c-dbbee196f5c5.png)

Vous pouvez alors tester la commande créée, à savoir _« OK Google, active le dernier enregistrement »_

Remarque : il faut parfois environ 1 minute pour que Google reconnaisse la commande.
