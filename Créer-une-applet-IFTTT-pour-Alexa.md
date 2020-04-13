Voici les instructions pour créer une nouvelle commande vocale personnalisée qui sera exécutée par Alexa.

**Attention** : il faut utiliser le mot-clé « **déclenche** » avant la phrase indiquée à Alexa.

Exemple : on va supposer qu'on souhaite lire le dernier enregistrement avec la commande vocale : 
> « lance le dernier enregistrement »

Alors, il faudra dire à Alexa : 
> « Alexa, **déclenche** lance le dernier enregistrement »

Elle répondra alors : 
> « Envoi à IFTTT en cours… »

Ce mot-clé « **déclenche** » n'est pas très gracieux et vous devrez en tenir compte lorsque vous créerez votre commande vocale.

## Création de l'applet

Pour ce faire, se rendre sur https://ifttt.com/create

## Configuration de la commande vocale

On va d'abord cliquer sur **THIS** : 
![Capture d'écran avec "this" cerclé de rouge](https://user-images.githubusercontent.com/946315/71764768-6206e500-2eec-11ea-97d4-73b7ad0f2270.JPG)

Ensuite on cherche le service à utiliser. Ici il s'agit de **Amazon Alexa** :
![Capture d'écran avec "Amazon Alexa" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783094-146ca400-2fe2-11ea-8cdd-3058d80c58d2.JPG)

Plusieurs actions sont alors proposées. On va choisir la première, _« Say a specific phrase »_ : 
![Capture d'écran avec "Say a specific phrase" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783107-3c5c0780-2fe2-11ea-9eec-4aba935a01c8.JPG)

On indique ensuite la commande vocale qui va déclencher l'action (ici ça sera _« lance le dernier enregistrement »_) : 
![Capture d'écran avec le texte marqué en jaune](https://user-images.githubusercontent.com/946315/71783118-6b727900-2fe2-11ea-9e1d-467d3f5b1ac6.JPG)

Enfin on clique sur **Create Trigger**.

## Récupération de l'URL

Via le site https://assistant.kodono.info/freebox/ vous avez une section – nommée _« Pour les utilisateurs avancés, créez vos propres actions »_ – pour créer des commandes personnalisées, avec une télécommande de Freebox qui peut vous aider.

Afin de lancer le dernier enregistrement de la Freebox, il faudra créer une commande qui enchaine ces actions : <kbd>enregistrements</kbd>+<kbd>ok</kbd>

La commande <kbd>enregistrements</kbd> est [un raccourci](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-personnalis%C3%A9es) qui permet d'accéder directement aux enregistrements.  
Ensuite on lance un <kbd>ok</kbd> pour lancer le premier enregistrement de la liste.

L'interface de https://assistant.kodono.info/freebox/ vous donnera une URL unique à utiliser et qui ressemblera à :   
https://assistant-api.kodono.info/fbx/OTI4OTsjwYTjZIxNDNjMw__/?c=enregistrements,ok

## Configuration de l'action

Retour sur IFTTT en cliquant sur **THAT** :
![Capture d'écran avec "That" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783130-8cd36500-2fe2-11ea-87aa-812b41939290.JPG)

On va utiliser le service qui se nomme **Webhook** :
![Capture d'écran avec "Webhooks" cerclé de rouge](https://user-images.githubusercontent.com/946315/71764954-bc08aa00-2eee-11ea-93d8-b401daf647e7.JPG)

Puis on choisit **Make a web request** : 
![Capture d'écran avec "Make a web request" cerclé de rouge](https://user-images.githubusercontent.com/946315/71764964-d8a4e200-2eee-11ea-95c6-b605688015a7.JPG)

Dans l'écran suivant, il suffit de **renseigner l'URL** générée à l'étape précédente et de cliquer sur **Create Action** : 
![Capture d'écran avec les zones importantes marquées en jaune](https://user-images.githubusercontent.com/946315/71764992-2ae60300-2eef-11ea-84a9-1cf951e07e22.JPG)

## Dernière étape

Il suffit de cliquer sur **Finish** :   
![Capture d'écran avec "Finish" cerclé de rouge](https://user-images.githubusercontent.com/946315/71783147-bee4c700-2fe2-11ea-9d0f-5585dab022f2.JPG)

Vous pouvez alors tester la commande créée, à savoir _« Alexa, **déclenche** lance le dernier enregistrement »_
