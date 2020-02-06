## L'assistant répond-il aux ordres vocaux ?

Lorsque vous lancez une commande à l'assistant vocal, que répond-il ? S'il dit `Je n'ai pas compris` ou une réponse similaire, alors voir ci-dessous.

Si vous utilisez **Google**, vous devez vérifier les points suivants :  
  1. Est-ce le **même compte Google** utilisé sur le Google Home et IFTTT ? Vous pouvez le vérifier en allant sur https://ifttt.com/google_assistant/settings   
  2. La connexion entre Google et IFTTT est-elle bien **active** ? Vous pouvez le vérifier en allant sur https://ifttt.com/google_assistant/settings   
  3. Vérifier qu'il n'y a pas un problème de communication entre Google et IFTTT en allant sur https://ifttt.com/activity   
   ![Capture](https://user-images.githubusercontent.com/946315/54748009-b72d7080-4bd0-11e9-963e-b3d19873dabe.PNG)

Si vous utilisez **Alexa**, alors contactez-moi sur **assistant@kodono.info**.

## L'assistant comprend les ordres vocaux

Si l'assistant répond bien à vos injonctions, alors il va falloir creuser un peu plus pour trouver le problème.

### 1. Vérification du code télécommande

Vérifiez que le **code télécommande est correct** (cela arrive très souvent que les gens se trompent). Si vous vous êtes trompé, vous pouvez le modifier sur [votre profil](https://assistant.kodono.info/freebox/).

### 2. Relancer l'application du Freestore

Vous pouvez essayer de relancer l'application **Assistant Cloud** sur le Freestore depuis le Freebox Player et vérifiez si cela refonctionne. Si vous êtes obligé de faire ça à chaque redémarrage de la Freebox, alors [mettre un bail statique au Player](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Trouver-pourquoi-cela-ne-fonctionne-pas#mettre-un-bail-statique-au-player).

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

Il se peut que votre box ait changé d'adresse : 
  1. Aller sur http://mafreebox.freebox.fr/ depuis **UN ORDINATEUR** (cela ne fonctionne pas depuis un mobile ou une tablette) et depuis son réseau local  
  2. Se connecter (afin d'accéder à l'interface Web de la Freebox)  
  3. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
  4. Aller dans **Gestion des ports**
  5. Repérer la section qui indique les informations ci-dessous : 
      ![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)
  6. Vérifier que la redirection est bien faite en direction de votre **Freebox Player**, sinon éditer l'entrée et choisir le Freebox Player dans la liste déroulante 

##### Mettre un bail statique au Player

Si la Freebox n'était pas sélectionnée, ou si vous êtes obligé de relancer l'application du Freestore après chaque redémarrage, alors il faut s'assurer que le Freebox Player à un bail statique : 
  1. Aller sur http://mafreebox.freebox.fr/ depuis **UN ORDINATEUR** (cela ne fonctionne pas depuis un mobile ou une tablette), et depuis son réseau local
  2. Se connecter (afin d'accéder à l'interface Web de la Freebox)  
  3. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
  4. Aller dans **DHCP**
  5. Cliquer sur l'onglet **Baux Actifs**
  6. Chercher la ligne avec le Freebox Player puis noter l'adresse IP, et vérifier que la colonne **Baux Statique** indique **Non** : il faudra retenir l'**adresse MAC** (qui contient des ":") et l'**adresse IP** (qui contient des ".")
       ![Capture](https://user-images.githubusercontent.com/946315/55287619-95d83b80-53ab-11e9-9b08-e51b40394ab7.PNG)
  7. Cliquer sur l'onglet **Baux Statiques**
  8. Cliquer sur **Ajouter un bail DHCP statique**
  9. Dans **Adresse MAC**, sélectionner le Freebox Player (en s'assurant que l'adresse MAC correspond à celle repérée dans l'onglet **Baux Actifs**)    
        ![Capture](https://user-images.githubusercontent.com/946315/55287639-f10a2e00-53ab-11e9-8aba-eb7bbfa2d419.PNG)
  10. Cliquer sur **Sauvegarder** puis **redémarrer le Freebox Player**
  11. Finalement, refaire les étapes du paragraphe précédent, c'est-à-dire :  
    - Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**  
    - Aller dans **Gestion des ports**  
    - Repérer la section qui indique les informations ci-dessous :   
       ![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)  
    - Vérifier que la redirection est bien faite en direction de votre **Freebox Player**, sinon éditer l'entrée et choisir le Freebox Player dans la liste déroulante  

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