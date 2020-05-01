## L'assistant répond-il aux ordres vocaux ?

Lorsque vous lancez une commande à l'assistant vocal, que répond-il ? S'il dit `Je n'ai pas compris` ou une réponse similaire, alors voir ci-dessous.

Si vous utilisez **Google**, vous devez vérifier les points suivants :  
  1. Est-ce le **même compte Google** utilisé sur le Google Home et IFTTT ? Vous pouvez le vérifier en allant sur https://ifttt.com/google_assistant/settings   
  2. La connexion entre Google et IFTTT est-elle bien **active** ? Vous pouvez le vérifier en allant sur https://ifttt.com/google_assistant/settings   
  3. Vérifier qu'il n'y a pas un problème de communication entre Google et IFTTT en allant sur https://ifttt.com/activity   
   ![Capture](https://user-images.githubusercontent.com/946315/54748009-b72d7080-4bd0-11e9-963e-b3d19873dabe.PNG)

Si vous utilisez **Alexa**, alors contactez-moi sur le tchat du site https://assistant.kodono.info/freebox/ ou par email sur **assistant@kodono.info**.

## L'assistant comprend les ordres vocaux

Si l'assistant répond bien à vos injonctions, alors il va falloir creuser un peu plus pour trouver le problème.

### 1. Vérification du code télécommande

Vérifiez que le **code télécommande est correct** (cela arrive très souvent que les gens se trompent) : [consultez cette page pour le trouver](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Comment-trouver-le-code-t%C3%A9l%C3%A9commande-la-Freebox-%3F). Si vous vous êtes trompé, vous pouvez le modifier sur [votre profil](https://assistant.kodono.info/freebox/).

### 2. Relancer l'application du Freestore

Vous pouvez essayer de relancer l'application **Assistant Cloud** sur le Freestore depuis le Freebox Player et vérifiez si cela refonctionne. Pour ce faire, [suivez cette procédure](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Reconfigurer-la-Freebox#solution).

Si vous êtes obligé de faire ça à chaque redémarrage de la Freebox, alors [mettre un bail statique au Player](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Trouver-pourquoi-cela-ne-fonctionne-pas#mettre-un-bail-statique-au-player).

### 3. Vérification de IFTTT (pour Google uniquement)

Si vous utilisez Google comme Assistant, vérifiez que le problème n'est pas dû à IFTTT / Google en allant sur https://ifttt.com/activity
   ![Capture](https://user-images.githubusercontent.com/946315/54748009-b72d7080-4bd0-11e9-963e-b3d19873dabe.PNG)

### 4. Vérification de votre adresse IP publique et ports disponibles

Il se peut que votre adresse IPv4 n'ait pas été correctement détectée.
Pour la vérifier : 
* Aller sur http://mafreebox.freebox.fr/login.php
* Se connecter
* Double-cliquer sur **"État de la Freebox"**
* Cliquer sur l'onglet **"État Internet"**
* Dans **"Adresse IPv4"** vous devez avoir votre IP suivie par une information concernant les ports disponibles
  ![Capture](https://user-images.githubusercontent.com/946315/73920934-b1af4680-48c6-11ea-9b44-1f3cc1e9898d.JPG)  
* Se rendre sur https://assistant.kodono.info/freebox/ puis vérifier que l'**adresse IP indiquée correspond**, et que le **port de la Freebox correspond** à la plage de ports disponibles :  
  ![Capture](https://user-images.githubusercontent.com/946315/73920574-f4245380-48c5-11ea-9c68-c1dd22a3c6cb.JPG)
  ![Capture](https://user-images.githubusercontent.com/946315/73920634-14eca900-48c6-11ea-864f-a3083d3fbce4.JPG)

Ci-dessus on voit que mon IP correspond (_82.64.24.7_), et que le port (_4692_) de ma Freebox est bien compris entre 0 et 65535.

**Si ce problème arrive régulièrement**, alors il est possible que vous n'ayez pas d'adresse IP fixe. Il faut donc faire deux choses : 
  1. Se connecter à son espace abonnée Free : https://subscribe.free.fr/login/ — à la rubrique **Ma Freebox**, cliquer sur le lien **Disposez d'une adresse IP Fixe** (un délai de 72h est nécessaire);
  2. Une fois l'adresse IP fixe établie par Free, vous pouvez la modifier sur votre profil Assistant Cloud.

### 5. Vérification de l'adresse IP du Freebox Player

1. Aller sur http://mafreebox.freebox.fr/ depuis son réseau local **et depuis un ordinateur** (cela ne fonctionne pas depuis un smartphone ou une tablette)
2. Se connecter (afin d'accéder à l'interface Web de la Freebox) : si le mot de passe n'est pas connu, cliquer sur _"J'ai perdu mon mot de passe"_  
  ![Capture d'écran de la page de connexion de Freebox OS](https://user-images.githubusercontent.com/946315/67637621-9d79a780-f8dc-11e9-979a-3daa974bed36.JPG)
3. Double-cliquer sur **Périphériques Réseau** :  
![Capture d'écran de l'interface de Freebox OS avec la partie Périphériques Réseau en surbrillance](https://user-images.githubusercontent.com/946315/74930034-139aa080-53dd-11ea-880b-f1f15af2cf67.png)
4. Chercher votre Freebox puis double-cliquer dessus :   
![Capture](https://user-images.githubusercontent.com/946315/74930162-4c3a7a00-53dd-11ea-9344-1cfb7093c51b.png)
5. Cliquer sur l'onglet **Connectivité** puis repérer l'adresse _joignable_ et _active_ qui **commence par 192.168.** :   
![Capture](https://user-images.githubusercontent.com/946315/74930321-9cb1d780-53dd-11ea-9a68-371fc2597859.png)
6. Bien **noter l'adresse** (dans cet exemple il va s'agir de _192.168.0.33_), puis fermer la fenêtre.
7. Double-cliquer sur **Paramètres de la Freebox**   
![Capture d'écran de l'interface de Freebox OS avec la partie Paramètres de la Freebox en surbrillance](https://user-images.githubusercontent.com/946315/67637651-e7fb2400-f8dc-11e9-8d5f-513076e0c3ee.JPG)
8. Cliquer sur l'onglet **Mode avancé**  
9. Double-cliquer sur **Gestion des ports**  
![Capture d'écran de l'interface de Freebox OS avec la partie Gestion des ports en surbrillance](https://user-images.githubusercontent.com/946315/67637677-34466400-f8dd-11e9-8192-0a3bb3cb7cf6.JPG)
10. Repérer la section qui indique les informations ci-dessous :   
![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)
11. Cliquer sur l'icône pour modifier, puis vérifier que dans **IP Destination** vous avez la **même chose que l'adresse notée à l'étape 5 et 6** (dans notre exemple, il s'agit de _192.168.0.33_)   
![Capture d'écran de l'interface de Freebox OS avec les champs d'ajout de redirection qui sont remplis](https://user-images.githubusercontent.com/946315/67637737-cf3f3e00-f8dd-11e9-9b66-c4bb5d839246.JPG)
12. Si l'adresse est différente, alors modifier **IP Destination** avec la bonne information, puis enregistrer.

Si vous constatez que ce problème se répète souvent, alors il peut être nécessaire de [mettre un bail statique à votre Freebox](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Mettre-un-bail-statique-au-Player).

### 6. Vérification du port de redirection

Vous pouvez vérifier si le port de redirection est correct.

1. Aller sur http://mafreebox.freebox.fr/ depuis **UN ORDINATEUR** (cela ne fonctionne pas depuis un mobile ou une tablette)
2. Se connecter (afin d'accéder à l'interface Web de la Freebox)  
3. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
4. Aller dans **Gestion des ports**
5. Repérer la section qui indique les informations ci-dessous : 
   ![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)
6. Vérifier que le port (indiqué par **WAN**) est le même que celui indiqué sur [votre profil](https://assistant.kodono.info/freebox/)
   ![Capture d'écran comparant les ports entre les deux sites](https://user-images.githubusercontent.com/946315/71782723-a3c38880-2fdd-11ea-9a66-7e4d4d3662c4.JPG)

S'il y a une différence vous pouvez soit relancer l'application **"Assistant Cloud"** depuis le Freestore sur votre Freebox Player, soit modifier le port sur votre profil directement.

### 7. Test en local

Testez localement si votre Freebox réagit aux commandes. Pour cela : 
  1. Se rendre sur http://mafreebox.freebox.fr/ depuis **un ordinateur** (selon ne fonctionne pas depuis un mobile ou une tablette), et depuis votre réseau local
  2. Se connecter à l'interface Web de votre Freebox
  3. Se rendre dans **Périphériques Réseau**
  4. Repérer le **Freebox Player** et double-cliquer dessus
  5. Se rendre dans l'onglet **Connectivité** afin de trouver l'adresse IPv4 joignable et active de votre Freebox (ci-dessous il s'agit de 192.168.0.33)   
    ![Capture](https://user-images.githubusercontent.com/946315/54670275-92af9680-4af3-11e9-8177-f899b3634c56.PNG)
  6. Dans votre navigateur Web, entrer l'URL suivante : http://192.168.0.33/pub/remote_control?key=power&code=12345678 **en remplaçant** l'IP 192.168.0.33 par **celle trouvée à l'étape 4**, et en remplaçant le code 12345678 par **votre code télécommande**
  7. Votre Freebox devrait s'allumer/s'éteindre

### 8. Me contacter

Après tous ces tests, [contactez moi via le forum](https://github.com/Aymkdn/assistant-freebox-cloud/issues/new) pour m'indiquer le résultat, ou vous pouvez me joindre par email (assistant@kodono.info).