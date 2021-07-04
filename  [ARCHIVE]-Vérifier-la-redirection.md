# Solution
 
1. Aller sur http://mafreebox.freebox.fr/login.php depuis son réseau local **et depuis un ordinateur** (cela ne fonctionne pas depuis un smartphone ou une tablette)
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
10. Une ligne comme celle ci-dessous doit apparaitre <span><span><span></span></span></span> :    
   a. Dans la colonne **"IP Source"** vous devez avoir **37.187.125.171**   
   b. Dans la colonne **"Redirection"**, le nombre qui suit **WAN** est votre **numéro de port** (dans cet exemple il s'agit de _1981_) <span><span><span></span></span></span>  
   c. Cliquer sur **l'icône pour éditer la ligne**   
   ![Capture d'écran de l'interface](https://user-images.githubusercontent.com/946315/81495898-ec54c080-92b3-11ea-96a3-7e5207b1d8f2.png)

11. Une fenêtre s'ouvre qui doit ressembler à ça :     
   ![Capture d'écran de l'interface de Freebox OS avec les champs d'ajout de redirection qui sont remplis](https://user-images.githubusercontent.com/946315/67637737-cf3f3e00-f8dd-11e9-9b66-c4bb5d839246.JPG)
12. Vérifier que le champ **"Destination"** contient la même adresse qui a été trouvée ci-dessus à l'étape 5 et 6 – **si elles sont différentes**, alors la remplacer par celle notée à l'étape 5 et 6   
   ![Capture d'écran de l'interface de Freebox OS avec le champs Destination en surbrillance](https://user-images.githubusercontent.com/946315/81495947-51101b00-92b4-11ea-85fa-312fab4e9689.png)

13. Cliquer sur **Sauvegarder**