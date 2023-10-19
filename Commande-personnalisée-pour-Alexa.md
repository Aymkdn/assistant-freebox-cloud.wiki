Voici les instructions pour créer une nouvelle commande vocale personnalisée qui sera exécutée par Alexa.

Exemple – on va supposer qu'on souhaite lire le dernier enregistrement effectué avec la Freebox grâce à la commande vocale suivante :

> « Alexa, lance le dernier enregistrement »

# Utilisation d'URL Switch

Il existe [la skill "URL Switch"](https://www.amazon.fr/Virtual-Smart-Home-URL-Switch/dp/B0BD8PP22L) qui permet de créer des objets connectés qui vont ensuite appeler un lien.

## Activer la skill

Commencez par activer [la skill "URL Switch"](https://www.amazon.fr/Virtual-Smart-Home-URL-Switch/dp/B0BD8PP22L).

## Création d'un objet dédié

On va maintenant créer un objet _"bouton dernier enregistrement"_ en allant sur https://www.virtualsmarthome.xyz/url_switch/ – pour ce qui est de l'URL à appeler, voir ci-après.

## Récupération de l'URL

Via le site https://assistant.kodono.info/freebox/ vous avez une section – nommée _« Pour les utilisateurs avancés, créez vos propres actions »_ – pour créer des commandes personnalisées.

Afin de lancer le dernier enregistrement de la Freebox, il faudra créer une commande qui enchaine ces actions : <kbd>enregistrements</kbd>+<kbd>ok</kbd>

La commande <kbd>enregistrements</kbd> est [un raccourci](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-personnalis%C3%A9es) qui permet d'accéder directement aux enregistrements.  
Ensuite on lance un <kbd>ok</kbd> pour lancer le premier enregistrement de la liste.

L'interface de https://assistant.kodono.info/freebox/ vous donnera une URL unique à utiliser et qui ressemblera à :     
https://assistant-api.kodono.info/fbx/OTI4OTsjwYTjZIxNDNjMw__/?c=enregistrements,ok

## Création d'une routine

Une fois l'objet _"bouton dernier enregistrement"_ créé, il devrait apparaitre dans Alexa.

Ouvrir l'application Amazon Alexa, puis cliquez sur le menu en bas à droit, et sur **Routines** :   
![capture d'écran avec le menu d'Alexa ouvert et routines cerclé de rouge](https://github.com/Aymkdn/assistant-freebox-cloud/assets/946315/067ef437-94b5-4be3-966f-5fd8897a7878)

**Ajouter une routine** en cliquant sur le ✚ :    
![capture d'écran montrant l'écran des routines avec le plus cerclé en rouge](https://user-images.githubusercontent.com/946315/87218320-de71f900-c351-11ea-90c4-bc9e3c4325cd.png)

Donner un nom à la routine – on va la nommer "lance le dernier enregistrement" :    
![capture d'écran sur la création d'une routine](https://user-images.githubusercontent.com/946315/87218321-de71f900-c351-11ea-98aa-43320037f453.png)

cliquer sur **"Lorsque cela se produit"** :   
![capture d'écran sur la création d'une routine](https://user-images.githubusercontent.com/946315/87218398-a7e8ae00-c352-11ea-81a7-feae214a429b.png)

Cliquer sur **Voix** :    
![l'icône voix est cerclée de rouge](https://user-images.githubusercontent.com/946315/87218433-e4b4a500-c352-11ea-882a-ee4244f198e9.png)

**Saisir la phrase** qui va déclencher l'action, puis cliquer sur **Suivant** – on va mettre la phrase « lance le dernier enregistrement » :    
![la phrase a été entrée dans la zone prévue](https://user-images.githubusercontent.com/946315/87218470-4e34b380-c353-11ea-9323-6ec4f6220bf0.png)

Cliquer sur **"Ajouter une action**" :    
![écran des routines avec ajouter une action cerclé en rouge](https://user-images.githubusercontent.com/946315/87218510-bbe0df80-c353-11ea-8952-57bafafca95b.png)

Choisir **Maison connectée** puis **Tous les appareils** :    
![capture d'écran avec IFTTT cerclé de rouge](https://github.com/Aymkdn/assistant-freebox-cloud/assets/946315/1cc77834-0687-4763-9b90-450c6dee95ed)

Dans l'écran suivant vous devriez voir l'appareil _"bouton dernier enregistrement"_. Cliquer dessus pour le sélectionner, puis choisissez d'activer l'alimentation :    
![capture d'écran](https://github.com/Aymkdn/assistant-freebox-cloud/assets/946315/d6ef3049-673d-4b55-9bfe-8164a998951f)

Il ne reste plus qu'à **Enregistrer** – en option, il est possible d'ajouter une action supplémentaire avec "Alexa dit" puis de choisir une phrase personnalisée, comme « OK, je lance le dernier enregistrement ».

La routine apparait ensuite dans la liste de vos routines :     
![capture d'écran avec une liste de routines](https://user-images.githubusercontent.com/946315/87218964-bdaca200-c357-11ea-96bf-7817f9d3551d.png)

Vous pouvez tester en disant : 
> « Alexa, lance le dernier enregistrement »



