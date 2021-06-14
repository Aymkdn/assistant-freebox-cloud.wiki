Dans certains cas, il est nécessaire de configurer manuellement sa Freebox. Pour ce faire : 
1. Aller sur http://mafreebox.freebox.fr/login.php depuis son réseau local – si vous vous connectez depuis un téléphone, cliquez d'abord sur **"Continuer avec la version Web"** (ne pas utiliser les applications)     
![Screenshot_20201012-115324](https://user-images.githubusercontent.com/946315/95733098-ee1b1980-0c81-11eb-8dea-f66c125a2864.jpg)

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
10. Cliquer sur **Ajouter une redirection**  
![Capture d'écran de l'interface de Freebox OS avec la partie Ajouter une redirection en surbrillance](https://user-images.githubusercontent.com/946315/67637709-82f3fe00-f8dd-11e9-9fdb-85839591eec2.JPG)
11. Dans **IP Destination**, taper **l'adresse notée à l'étape 5 et 6** (dans notre exemple il s'agit de _192.168.0.33_)
12. Dans **IP Source**, mettre **37.187.125.171**
13. Dans **Port de Début** et **Port de Fin**, mettre un nombre, au choix, compris entre 1200 et 65 000 (l'interface devrait indiquer si le nombre entré n'est pas possible). Indiquer le même nombre dans ces deux champs.     
  **ATTENTION** : il faut retenir le numéro du port !
14. Dans **Port de destination**, mettre **80**
15. Dans **Commentaires**, mettre "**Utilisé pour contrôler la Freebox avec un Assistant**"  
![Capture d'écran de l'interface de Freebox OS avec les champs d'ajout de redirection qui sont remplis](https://user-images.githubusercontent.com/946315/67637737-cf3f3e00-f8dd-11e9-9b66-c4bb5d839246.JPG)
16. Cliquer sur **Sauvegarder**
17. Les étapes précédentes doivent être répétées pour chaque Freebox supplémentaire (en modifiant le numéro du port de l'étape 13 à chaque fois)