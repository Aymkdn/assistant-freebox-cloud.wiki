# Page d'aide pour le contrôle de la Freebox à la voix

Posez vos questions en [cliquant ici ](https://github.com/Aymkdn/assistant-freebox-cloud/issues/new) (un compte Github est nécessaire pour pouvoir poster des questions)

## Comment créer mes propres commandes vocales ?

Supposons qu'on veuille faire le scénario suivant lorsqu'on dit *"lance le dernier enregistrement"* : 
  * allume la Freebox,
  * va dans Mes Enregistrements,
  * attend 4 secondes,
  * appuie sur OK

Pour cela on va utiliser IFTTT : 
1. On crée une applet : https://ifttt.com/create
2. On clique sur **✚ This**
3. On choisit le service **Google Assistant** (ou **Amazon Alexa**, ou tout autre déclencheur)
4. Dans le cas du **Google Assistant**, on va choisir l'action **Say a simple phrase**
5. Dans la zone **What do you want to say?** on indique notre phrase clé (par exemple : *lance le dernier enregistrement*)
6. On peut demander au Google Home qu'il réponde quelque chose grâce au champs **What do you want the Assistant to say in response?** (par exemple : *OK, je lance le dernier enregistrement*)
7. On choisit **French** pour la langue
8. On clique sur suivant puis on clique sur **✚ That**
9. On choisit le service **Assistant Freebox** puis on clique sur **Commande personnalisée**
10. Dans le champ **commande** on va entrer les différentes commandes voulues ([voir ici pour la liste possible](https://github.com/Aymkdn/assistant-freebox-cloud/wiki/Commandes-personnalis%C3%A9es)), ici ce sera : **power,enregistrements,wait4000,ok**
11. On clique sur les boutons pour finir

