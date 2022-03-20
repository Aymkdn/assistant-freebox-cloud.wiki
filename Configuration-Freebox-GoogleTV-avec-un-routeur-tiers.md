Si vous n'utilisez pas la Freebox Serveur comme routeur, alors il est nécessaire de configurer manuellement les redirections de port.

Le serveur Kodono doit pouvoir se connecter à votre routeur sur les ports `X` et `Y`.

Le port `X` va ensuite rediriger le trafic TCP vers le port `6466` de votre Freebox Player.   
Le port `Y` va quant à lui rediriger le trafic TCP vers le port `6467` de votre Freebox Player.

![schéma](https://user-images.githubusercontent.com/946315/159169886-dd84baf1-2c1e-486e-9e15-86507ae38e8e.png)

Pour que cela fonctionne, il faut donc que le serveur Kodono ait accès aux ports 6466 et 6467 de votre Freebox Player.

Les données techniques :
* Choisir la valeur de `X` entre 1500 et 65000 (ne pas utiliser ni 6466 ni 6467) ;
* Choisir la valeur de `Y` entre 1500 et 65000 (ne pas utiliser ni 6466 ni 6467) ;
* Restreindre l'accès aux ports `X` et `Y` à l'IPv4 du serveur Kodono : **37.187.125.171** ;
* Renvoyer les connexions entrantes de `X` vers le port `6466` du Freebox Player ;
* Renvoyer les connexions entrantes de `Y` vers le port `6467` du Freebox Player.