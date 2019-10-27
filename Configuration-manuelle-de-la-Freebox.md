Dans certains cas, il est nécessaire de manuellement configurer sa Freebox. Pour ce faire : 
1. Aller sur http://mafreebox.freebox.fr/ depuis son réseau local **et depuis un ordinateur** (cela ne fonctionne pas depuis un smartphone ou une tablette)
2. Se connecter (afin d'accéder à l'interface Web de la Freebox) : si le mot de passe n'est pas connu, cliquer sur *"J'ai perdu mon mot de passe"*   
  ![Capture d'écran de la page de connexion de Freebox OS](https://user-images.githubusercontent.com/946315/67637621-9d79a780-f8dc-11e9-979a-3daa974bed36.JPG)
3. Double-cliquer sur **Paramètres de la Freebox**   
![Capture d'écran de l'interface de Freebox OS avec la partie Paramètres de la Freebox en surbrillance](https://user-images.githubusercontent.com/946315/67637651-e7fb2400-f8dc-11e9-8d5f-513076e0c3ee.JPG)
4. Cliquer sur l'onglet **Mode avancé**  
5. Double-cliquer sur **Gestion des ports**  
![Capture d'écran de l'interface de Freebox OS avec la partie Gestion des ports en surbrillance](https://user-images.githubusercontent.com/946315/67637677-34466400-f8dd-11e9-8192-0a3bb3cb7cf6.JPG)
4. Cliquer sur **Ajouter une redirection**  
![Capture d'écran de l'interface de Freebox OS avec la partie Ajouter une redirection en surbrillance](https://user-images.githubusercontent.com/946315/67637709-82f3fe00-f8dd-11e9-9fdb-85839591eec2.JPG)
5. Dans **IP Destination**, choisir le **Freebox Player** (en cliquant sur la flèche pour afficher les options déroulantes)
6. Dans **IP Source**, mettre **37.187.125.171**
7. Dans **Port de Début** et **Port de Fin**, mettre la même valeur (un nombre, au choix, compris entre 1200 et 65 000, et l'interface devrait indiquer si le nombre entré n'est pas possible).  
  **ATTENTION** : il faut retenir le numéro du port !
8. Dans **Port de destination**, mettre **80**
9. Dans **Commentaires**, mettre "**Utilisé pour contrôler la Freebox avec un Assistant**"  
![Capture d'écran de l'interface de Freebox OS avec les champs d'ajout de redirection qui sont remplis](https://user-images.githubusercontent.com/946315/67637737-cf3f3e00-f8dd-11e9-9b66-c4bb5d839246.JPG)
10. Cliquer sur **Sauvegarder**
11. Les étapes précédentes doivent être répétées pour chaque Freebox supplémentaire (en modifiant le numéro du port de l'étape 9 à chaque fois)