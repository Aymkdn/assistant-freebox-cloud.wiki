Il est possible d'effectuer plusieurs actions à la suite avec IFTTT (cependant une seule action de type `webhook` peut être faite).

Prenons un exemple : _je souhaite dire « OK Google, passe en mode cinéma », ce qui va **lancer Netflix sur la Freebox et éteindre mes lumières Philips Hue** »_

Il faut d'abord s'assurer qu'on a activé les services associés aux actions souhaitées. Ici le service est lié à Philips Hue, il faut donc associer son compte avec le service via https://ifttt.com/hue.

Ensuite il faut se rendre sur https://platform.ifttt.com/ : cette plateforme va permettre d'enchainer plusieurs actions.

Il risque de vous demander un _"Company Name"_ : rentrez votre prénom, par exemple. Puis cliquez sur **Get Started** :   
![Capture](https://user-images.githubusercontent.com/946315/74513241-6f12ed00-4f0a-11ea-8867-cb1ca8eb003d.png)

Cliquez ensuite sur **Development Organization** où s'affiche votre prénom, puis sur **Personal Applets** : 
![Capture](https://user-images.githubusercontent.com/946315/74513353-aaadb700-4f0a-11ea-8f34-32d8b8db0544.png)
![Capture](https://user-images.githubusercontent.com/946315/74513384-bac59680-4f0a-11ea-9c4e-a323e1ab7cbd.png)

Choisir l'option **Private** puis **New Applet** :   
![Capture](https://user-images.githubusercontent.com/946315/74513477-f2344300-4f0a-11ea-934d-e514ffc92f0e.png)

Dans **Trigger**, on va choisir le service **Google Assistant** avec **Say a simple phrase** :   
![Capture](https://user-images.githubusercontent.com/946315/74513556-1f80f100-4f0b-11ea-9b67-628061ded1f8.png)

Ensuite on définit les phrases qui vont déclencher l'action. Ici ce sera _« OK Google, passe en mode cinéma »_ ainsi que _« OK Google, soirée ciné »_ :   
![Capture](https://user-images.githubusercontent.com/946315/74513621-46d7be00-4f0b-11ea-9018-d26c29d2678c.png)

On peut laisser _Another Way_ comme il est, ou alors vous pouvez entrer une troisième phrase qui va déclencher les actions.

L'étape d'après consiste à indiquer ce que Google va nous répondre. Ici ce sera _« Bon visionnage ! »_ :  
![Capture](https://user-images.githubusercontent.com/946315/74513750-97e7b200-4f0b-11ea-966a-5d42ccaf9cae.png)

On choisit bien entendu le **français** pour la langue :   
![Capture](https://user-images.githubusercontent.com/946315/74513838-c5346000-4f0b-11ea-8a58-11c12d200552.png)

On clique maintenant sur le bouton **Add Action** et on choisit le service. Dans notre exemple on souhaite d'abord allumer la Freebox et mettre Netflix (voir ["Récupération de l'URL"](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Cr%C3%A9er-une-applet-IFTTT-pour-Google#r%C3%A9cup%C3%A9ration-de-lurl) de cet autre tuto). Les commandes à envoyer à Assistant Cloud seront `power,wait5000,netflix`(c'est-à-dire "allume", puis "attend 5 secondes", puis "mets Netflix").
Pour activer Assistant Cloud, il est nécessaire d'utiliser le service **Webhooks** :   
![Capture](https://user-images.githubusercontent.com/946315/74514002-13496380-4f0c-11ea-9472-52406ffc14df.png)
![Capture](https://user-images.githubusercontent.com/946315/74514390-ba2dff80-4f0c-11ea-941b-b992b939bae1.png)

**Pas besoin de modifier "Method", "Content Type", ni "Body"**.

Et enfin on ajoute notre deuxième action en cliquant sur **Add Action**, puis en choisissant **Philips Hue** pour le service :    
![Capture](https://user-images.githubusercontent.com/946315/74514002-13496380-4f0c-11ea-9472-52406ffc14df.png)
![Capture](https://user-images.githubusercontent.com/946315/74514602-358fb100-4f0d-11ea-8025-7e4870887322.png)

On donne un **titre** et une **description** puis on enregistre :   
![Capture](https://user-images.githubusercontent.com/946315/74514642-4b9d7180-4f0d-11ea-9767-f719cb6b5318.png)

Il suffit maintenant de cliquer sur l'applet qui est apparue :   
![Capture](https://user-images.githubusercontent.com/946315/74514746-81daf100-4f0d-11ea-8398-ea95643a56af.png)

Puis on cliquer sur **Connect** :   
![Capture](https://user-images.githubusercontent.com/946315/74514806-a0d98300-4f0d-11ea-803a-d437709e481f.png)

Il va alors vous demander quelles lumières éteindre. Une fois terminé, vous êtes prêts pour votre soirée ciné !
