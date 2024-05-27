Le protocole TCP-IP permet une communication entre deux machines au niveau de la couche transport du modele OSI.

Il se deroule de la maniere suivante :

1. Connection

2. Transferts

3. Fin de la connection

### 1. Le client tente de se connecter en envoyant un paquet bonjour au serveur.

Pour cela, socket d'ecoute du serveur recoit le paquet bonjour

A la fin, ils se mettent d'accord sur un port ou ils vont travailler ensemble

### 2. Le client et le serveur font affaires.


### 3. Le client se deconnecte du serveur, ou bien le serveur met fin a la communication.

Ainsi, pour communiquer, on va utiliser socket

Source : https://fr.wikipedia.org/wiki/Transmission_Control_Protocol