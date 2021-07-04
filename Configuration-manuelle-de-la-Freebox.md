Dans certains cas, il est nécessaire de configurer manuellement sa Freebox. Pour ce faire : 
1. Aller sur http://mafreebox.freebox.fr/login.php depuis son réseau local – si vous vous connectez depuis un téléphone, cliquez d'abord sur **"Continuer avec la version Web"** (ne pas utiliser les applications)     
![image](https://user-images.githubusercontent.com/946315/124360248-058f9d80-dc29-11eb-9768-17c18a5fa148.png)

2. Se connecter (afin d'accéder à l'interface Web de la Freebox) : si le mot de passe n'est pas connu, cliquer sur _"J'ai perdu mon mot de passe"_  
   ![Capture d'écran de la page de connexion de Freebox OS](https://user-images.githubusercontent.com/946315/124360064-fc520100-dc27-11eb-9066-12cbfa8ae8c2.png)
3. Double-cliquer sur **Périphériques Réseau** :  
![Capture d'écran de l'interface de Freebox OS avec la partie Périphériques Réseau en surbrillance](https://user-images.githubusercontent.com/946315/124376914-7f676b80-dca9-11eb-88a1-dc20a302d512.png)
4. Chercher votre Freebox puis double-cliquer dessus :   
![Capture](https://user-images.githubusercontent.com/946315/124376996-e6852000-dca9-11eb-8f0c-d44e2ac3ea07.png)
5. Cliquer sur l'onglet **Connectivité** puis repérer l'adresse _joignable_ et _active_ qui **commence par 192.168.** :   
![Capture](https://user-images.githubusercontent.com/946315/124377069-60b5a480-dcaa-11eb-8f84-094bdf3f97e0.png)
6. Bien **noter l'adresse** (dans cet exemple il va s'agir de _192.168.0.33_), puis fermer la fenêtre.
7. Double-cliquer sur **Paramètres de la Freebox**   
![Capture d'écran de l'interface de Freebox OS avec la partie Paramètres de la Freebox en surbrillance](https://user-images.githubusercontent.com/946315/124360297-44255800-dc29-11eb-983a-a8faf2662f90.png)
8. Cliquer sur l'onglet **Mode avancé**  
9. Double-cliquer sur **Gestion des ports**  
![Capture d'écran de l'interface de Freebox OS avec la partie Gestion des ports en surbrillance](https://user-images.githubusercontent.com/946315/124377149-c013b480-dcaa-11eb-8fe1-ab92fb27e4b9.png)
10. Cliquer sur **Ajouter une redirection**  
![Capture d'écran de l'interface de Freebox OS avec la partie Ajouter une redirection en surbrillance](https://user-images.githubusercontent.com/946315/124377226-3dd7c000-dcab-11eb-83fb-c870100b67ea.png)
11. Dans **IP Destination**, taper **l'adresse notée à l'étape 5 et 6** (dans notre exemple il s'agit de _192.168.0.33_)
12. Dans **IP Source**, mettre **37.187.125.171**
13. Dans **Port de Début** et **Port de Fin**, mettre un nombre, au choix, compris entre 1200 et 65 000 (l'interface devrait indiquer si le nombre entré n'est pas possible). Indiquer le même nombre dans ces deux champs.     
  **ATTENTION** : il faut retenir le numéro du port !
14. Dans **Port de destination**, mettre **80**
15. Dans **Commentaires**, mettre "**Utilisé pour contrôler la Freebox avec un Assistant**"  
![Capture d'écran de l'interface de Freebox OS avec les champs d'ajout de redirection qui sont remplis](https://user-images.githubusercontent.com/946315/124377258-695aaa80-dcab-11eb-984d-593ba19eb22f.png)
16. Cliquer sur **Sauvegarder**
17. Les étapes précédentes doivent être répétées pour chaque Freebox supplémentaire (en modifiant le numéro du port de l'étape 13 à chaque fois)