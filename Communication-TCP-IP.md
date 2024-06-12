Le protocole TCP-IP permet une communication entre deux machines au niveau de la couche transport du modele OSI.

Il se deroule de la maniere suivante :

1. Connection

2. Transferts

3. Fin de la connection

### 1. Le client tente de se connecter en envoyant un paquet "bonjour" au serveur.

Pour cela, socket d'ecoute du serveur recoit le paquet bonjour

A la fin, ils se mettent d'accord sur un port ou ils vont travailler ensemble

### 2. Le client et le serveur font affaires.


### 3. Le client se deconnecte du serveur, ou bien le serveur met fin a la communication.

Ainsi, pour appliquer le protocol, on va devoir ;

Creer un port d'ecoute (celui specifie en argument)
Faire des liaisons individuelle avec les clients tentant de se connecter (se ref a comment irssi applique le protocole IRC, ou juste le protocole en lui meme)
Finalement, gerer les comm.


Source : https://fr.wikipedia.org/wiki/Transmission_Control_Protocol