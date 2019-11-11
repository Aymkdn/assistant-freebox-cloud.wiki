## L'assistant répond-il aux ordres vocaux ?

Lorsque vous lancez une commande à l'assistant vocal, que répond-il ? S'il dit `Je n'ai pas compris` ou une réponse similaire, alors :
* Si vous utilisez **Google**, vous devez vérifier les points suivants :  
 
  a. Est-ce le **même compte Google** utilisé sur le Google Home et IFTTT ? Vous pouvez le vérifier en allant sur https://ifttt.com/google_assistant/settings   
  b. La connexion entre Google et IFTTT est-elle bien **active** ? Vous pouvez le vérifier en allant sur https://ifttt.com/google_assistant/settings   
  c. Vérifier qu'il n'y a pas un problème de communication entre Google et IFTTT en allant sur https://ifttt.com/activity   
   ![Capture](https://user-images.githubusercontent.com/946315/54748009-b72d7080-4bd0-11e9-963e-b3d19873dabe.PNG)

⚠ Si l'assistant ne comprend pas vos ordres, alors le problème ne vient pas d'Assistant Cloud, et je ne peux pas vous aider... ⚠

## L'assistant comprend les ordres vocaux

Si l'assistant répond bien à vos injonctions, alors il va falloir creuser un peu plus pour trouver le problème.

### Relancer l'application du Freestore

Vous pouvez essayer de relancer l'application **Assistant Cloud** sur le Freestore depuis le Freebox Player et vérifiez si cela refonctionne. Si vous êtes obligé de faire ça à chaque redémarrage de la Freebox, alors [mettre un bail statique au Player](https://github.com/Aymkdn/assistant-freebox-cloud/wiki#mettre-un-bail-statique-au-player).

### Vérification du code télécommande

 * Vérifiez que le **code télécommande est correct** (cela arrive très souvent que les gens se trompent). Si vous vous êtes trompé, vous pouvez le modifier sur [votre profil](https://assistant.kodono.info/freebox/).

### Vérification des erreurs
 * Se rendre sur https://assistant.kodono.info/freebox/ et voir s'il y a une section "**Messages d'erreur**" qui est visible et qui expliquerait les problèmes que vous avez.

### Vérification de l'URL Webhook
  * Aller dans l'une des applets IFTTT que vous avez créées (https://ifttt.com/my_applets) puis l'éditer afin de voir l'URL utilisée dans la partie *Webhook*.

    Si l'URL contient "/fbx/**OyM_**/", alors elle est incorrecte : il faut retourner sur https://assistant.kodono.info/freebox/ dans la section **Commandes Vocales** et cliquer sur **Cliquer ici pour afficher la suite...**, puis vérifier l'URL fournie pour chaque commande.

    En effet, l'URL devrait plutôt ressembler à `https://assistant-api.kodono.info/fbx/Mac8IyVlODY6MWQ2MjI4MzU_/?c=on` (donc au lieu de "/fbx/**OyM_**/" on doit avoir une chaine plus longue ressemblant à "/fbx/**Mac8IyVlODY6MWQ2MjI4MzU_**/" ... cette chaine de caractères est unique pour chaque utilisateur).

### Vérification de IFTTT
 * Vérifiez que le problème n'est pas dû à IFTTT / Google en allant sur https://ifttt.com/activity
   ![Capture](https://user-images.githubusercontent.com/946315/54748009-b72d7080-4bd0-11e9-963e-b3d19873dabe.PNG)

### Vérification de l'adresse IP du Freebox Player
 * il se peut que votre box ait changé d'adresse : 
     1. Aller sur http://mafreebox.freebox.fr/ depuis son réseau local et se connecter (afin d'accéder à l'interface Web de la Freebox)  
     2. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
     3. Aller dans **Gestion des ports**
     4. Repérer la section qui indique les informations ci-dessous : 
      ![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)
     5. Vérifier que la redirection est bien faite en direction de votre **Freebox Player**, sinon éditer l'entrée et choisir le Freebox Player dans la liste déroulante 

     ##### Mettre un bail statique au Player

     Si la Freebox n'était pas sélectionnée, ou si vous êtes obligé de relancer l'application du Freestore après chaque redémarrage, alors il faut s'assurer que le Freebox Player à un bail statique : 
     1. Aller sur http://mafreebox.freebox.fr/ depuis son réseau local et se connecter (afin d'accéder à l'interface Web de la Freebox)  
     2. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
     3. Aller dans **DHCP**
     4. Cliquer sur l'onglet **Baux Actifs**
     5. Chercher la ligne avec le Freebox Player puis noter l'adresse IP, et vérifier que la colonne **Baux Statique** indique **Non** : il faudra retenir l'adresse MAC (qui contient des ":") et l'adresse IP (qui contient des ".")
       ![Capture](https://user-images.githubusercontent.com/946315/55287619-95d83b80-53ab-11e9-9b08-e51b40394ab7.PNG)
     6. Cliquer sur l'onglet **Baux Statiques**
     7. Cliquer sur **Ajouter un bail DHCP statique**
     8. Dans **Adresse MAC**, sélectionner le Freebox Player (en s'assurant que l'adresse MAC correspond à celle repérée dans l'onglet **Baux Actifs**)    
        ![Capture](https://user-images.githubusercontent.com/946315/55287639-f10a2e00-53ab-11e9-8aba-eb7bbfa2d419.PNG)
     9. Cliquer sur **Sauvegarder** puis **redémarrer le Freebox Player**
     10. Finalement, refaire les étapes du paragraphe précédent, c'est-à-dire :  
       - Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**  
       - Aller dans **Gestion des ports**  
       - Repérer la section qui indique les informations ci-dessous :   
           ![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)  
       - Vérifier que la redirection est bien faite en direction de votre **Freebox Player**, sinon éditer l'entrée et choisir le Freebox Player dans la liste déroulante

### Vérification de votre adresse IP publique

Se rendre sur https://assistant.kodono.info/freebox/ et sur https://www.whatismyip.com/fr/ afin de vérifier que l'adresse IPv4 est la même : 
![Capture](https://user-images.githubusercontent.com/946315/55327839-49642d00-548b-11e9-95ee-2de2d6f80f5b.PNG)

S'il y a une différence, il est possible que vous n'ayez pas d'adresse IP fixe. Il faut donc faire deux choses : 
1. Se connecter à son espace abonnée Free : https://subscribe.free.fr/login/ — à la rubrique **Ma Freebox**, cliquer sur le lien **Disposez d'une adresse IP Fixe** (un délai de 72h est nécessaire);
2. Une fois l'adresse IP fixe établie, merci de me prévenir sur assistant@kodono.info (en me précisant l'email utilisé pour vous enregistrer ainsi que votre nouvelle adresse IP).

### Vérification du port de redirection

1. Aller sur http://mafreebox.freebox.fr/ depuis son réseau local et se connecter (afin d'accéder à l'interface Web de la Freebox)  
2. Aller dans **Paramètres de la Freebox**, onglet **Mode avancé**
3. Aller dans **Gestion des ports**
4. Repérer la section qui indique les informations ci-dessous : 
   ![Capture](https://user-images.githubusercontent.com/946315/55190715-aff1fe00-51a0-11e9-8e2f-d03840661a0a.PNG)
5. Vérifier que le port (indiqué par **WAN**) est le même que celui indiqué sur [votre profil](https://assistant.kodono.info/freebox/)
   ![Capture](https://user-images.githubusercontent.com/946315/55328702-42d6b500-548d-11e9-9bf6-506855f4cf73.PNG)

S'il y a une différence vous pouvez soit relancer l'application "Assistant Cloud" depuis le Freestore, soit me contacter sur assistant@kodono.info (en me précisant l'email utilisé pour vous enregistrer ainsi que le port à utiliser).

### Test d'une commande personnalisée
 * Sinon, essayez une commande personnalisée : sur [votre profil](https://assistant.kodono.info/freebox/), allez à la section "**Créer mes propres actions**" puis choisissez une action, cliquez sur **Ajouter** puis sur le bouton **Tester**.

### Test en local
 * Enfin, la dernière chose à faire est de tester localement si votre Freebox réagit aux commandes. Pour cela : 
    1. Se rendre sur http://mafreebox.freebox.fr/ (depuis votre réseau local) puis se connecter à l'interface Web de votre Freebox
    2. Se rendre dans **Périphériques Réseau**
    3. Repérer le **Freebox Player** et double-cliquer dessus
    4. Se rendre dans l'onglet **Connectivité** afin de trouver l'adresse IPv4 joignable et active de votre Freebox (ci-dessous il s'agit de 192.168.0.33)   
    ![Capture](https://user-images.githubusercontent.com/946315/54670275-92af9680-4af3-11e9-8177-f899b3634c56.PNG)
    5. Dans votre navigateur Web, entrer l'URL suivante : http://192.168.0.33/pub/remote_control?key=power&code=12345678 **en remplaçant** l'IP 192.168.0.33 par **celle trouvée à l'étape 4**, et en remplaçant le code 12345678 par **votre code télécommande**
    6. Votre Freebox devrait s'allumer/s'éteindre

### Me contacter
* Après tous ces tests, [contactez moi](https://github.com/Aymkdn/assistant-freebox-cloud/issues/new) pour m'indiquer le résultat.