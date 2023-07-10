Voici les instructions pour créer une nouvelle commande vocale personnalisée qui sera exécutée par Alexa.

Exemple – on va supposer qu'on souhaite lire le dernier enregistrement effectué avec la Freebox grâce à la commande vocale suivante :

> « Alexa, lance le dernier enregistrement »

Je vous propose deux solutions : 
  * soit l'utilisation d'une skill Alexa
  * soit l'utilisation de IFTTT

# Solution 1 : Utilisation d'URL Switch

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

# Solution 2 : Utilisation de IFTTT

## Compte IFTTT

Il est nécessaire d'avoir un compte sur le site https://ifttt.com/ 

Si vous n'avez pas de compte IFTTT, vous devez en créer un :
1. Aller sur https://ifttt.com/join 
2. Si vous avez un compte Google, alors cliquer sur **"Continue with Google"** , sinon cliquer sur **"Sign Up"** en bas de page : 
![Capture d'écran du site de IFTTT avec le bouton Google en surbrillance](https://user-images.githubusercontent.com/946315/87218607-a4eebd00-c354-11ea-8599-ae9046d33489.png)  

Une fois le compte créé, il faut associer Alexa à son compte IFTTT.  
Se rendre sur https://ifttt.com/amazon_alexa et cliquer sur **Connect** :   
![Capture d'écran avec Connect cerclé de rouge](https://user-images.githubusercontent.com/946315/87218705-5d1c6580-c355-11ea-904c-37ec779516c8.PNG)

## Création d'une applet IFTTT

Une fois Amazon Alexa et IFTTT liés, il faut créer une applet (voir instructions ci-dessous).

### Configuration de la commande vocale

Depuis la page https://ifttt.com/create on va d'abord cliquer sur **THIS** : 
![Capture d'écran avec "this" cerclé de rouge](https://user-images.githubusercontent.com/946315/71764768-6206e500-2eec-11ea-97d4-73b7ad0f2270.JPG)

Ensuite on cherche le service à utiliser. Ici il s'agit de **Amazon Alexa** :
![Capture d'écran avec "Amazon Alexa" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783094-146ca400-2fe2-11ea-8cdd-3058d80c58d2.JPG)

Plusieurs actions sont alors proposées. On va choisir la première, _« Say a specific phrase »_ : 
![Capture d'écran avec "Say a specific phrase" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783107-3c5c0780-2fe2-11ea-9eec-4aba935a01c8.JPG)

On indique ensuite la commande vocale qui va déclencher l'action (ici ça sera _« lance le dernier enregistrement »_) : 
![Capture d'écran avec le texte marqué en jaune](https://user-images.githubusercontent.com/946315/71783118-6b727900-2fe2-11ea-9e1d-467d3f5b1ac6.JPG)

Enfin on clique sur **Create Trigger**.

### Récupération de l'URL

Via le site https://assistant.kodono.info/freebox/ vous avez une section – nommée _« Pour les utilisateurs avancés, créez vos propres actions »_ – pour créer des commandes personnalisées.

Afin de lancer le dernier enregistrement de la Freebox, il faudra créer une commande qui enchaine ces actions : <kbd>enregistrements</kbd>+<kbd>ok</kbd>

La commande <kbd>enregistrements</kbd> est [un raccourci](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-personnalis%C3%A9es) qui permet d'accéder directement aux enregistrements.  
Ensuite on lance un <kbd>ok</kbd> pour lancer le premier enregistrement de la liste.

L'interface de https://assistant.kodono.info/freebox/ vous donnera une URL unique à utiliser et qui ressemblera à :     
https://assistant-api.kodono.info/fbx/OTI4OTsjwYTjZIxNDNjMw__/?c=enregistrements,ok

### Configuration de l'action

Retour sur IFTTT en cliquant sur **THAT** :   
![Capture d'écran avec "That" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783130-8cd36500-2fe2-11ea-87aa-812b41939290.JPG)

On va utiliser le service qui se nomme **Webhook** :   
![Capture d'écran avec "Webhooks" cerclé de rouge](https://user-images.githubusercontent.com/946315/71764954-bc08aa00-2eee-11ea-93d8-b401daf647e7.JPG)

Puis on choisit **Make a web request** :    
![Capture d'écran avec "Make a web request" cerclé de rouge](https://user-images.githubusercontent.com/946315/71764964-d8a4e200-2eee-11ea-95c6-b605688015a7.JPG)

Dans l'écran suivant, il suffit de **renseigner l'URL** générée à l'étape précédente et de cliquer sur **Create Action** :    
![Capture d'écran avec les zones importantes marquées en jaune](https://user-images.githubusercontent.com/946315/71764992-2ae60300-2eef-11ea-84a9-1cf951e07e22.JPG)

Il suffit enfin de cliquer sur **Finish** :   
![Capture d'écran avec "Finish" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783147-bee4c700-2fe2-11ea-9d0f-5585dab022f2.JPG)

### Test de la phrase

À partir d'ici il est possible de tester, en disant exactement la phrase ci-dessous : 
> « Alexa, **déclenche** lance le dernier enregistrement »

Elle répondra alors : 
> « Envoi à IFTTT en cours… »

**Il est nécessaire d'utiliser le mot-clé « _déclenche_ » après "Alexa", ce qui n'est pas très gracieux… Cependant, grâce à la création d'une routine, on peut avoir une phrase plus naturelle – voir ci-dessous.**

## Création d'une routine dans Alexa

Les étapes ci-dessous ne sont pas nécessaires, mais permettent d'avoir une interaction plus fluide avec Alexa.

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

Choisir **IFTTT** :    
![capture d'écran avec IFTTT cerclé de rouge](https://user-images.githubusercontent.com/946315/87218540-04989880-c354-11ea-8276-bf7bd9d9f39c.png)

Dans l'écran suivant vous devriez voir la commande « lance le dernier enregistrement » qui est listée. Cliquer dessus pour la sélectionner, puis sur suivant :    
![capture d'écran](https://user-images.githubusercontent.com/946315/87218870-0fa0f800-c357-11ea-9004-6a63f7e0d2e2.png)

Il ne reste plus qu'à **Enregistrer** – en option, il est possible d'ajouter une action supplémentaire avec "Alexa dit" puis de choisir une phrase personnalisée, comme « OK, je lance le dernier enregistrement ».

La routine apparait ensuite dans la liste de vos routines :     
![capture d'écran avec une liste de routines](https://user-images.githubusercontent.com/946315/87218964-bdaca200-c357-11ea-96bf-7817f9d3551d.png)

Vous pouvez tester en disant : 
> « Alexa, lance le dernier enregistrement »

Grâce à cette astuce, fournie par Vincent, l'interaction avec Alexa est plus naturelle !