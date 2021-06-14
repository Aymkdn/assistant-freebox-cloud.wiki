Pour mettre un bail statique à le Freebox Player : 
  1. Aller sur http://mafreebox.freebox.fr/login.php depuis **UN ORDINATEUR** (cela ne fonctionne pas depuis un mobile ou une tablette), et depuis son réseau local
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