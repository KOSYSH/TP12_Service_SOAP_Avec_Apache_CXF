# TP12 – Service SOAP avec Apache CXF

## 1. Lancement du service et vérification du WSDL

Le projet Maven `soap-cxf-service` cible Java 17 et utilise Apache CXF pour publier le service SOAP. Nous lançons `Server` dans IntelliJ, puis nous ouvrons le [WSDL](http://localhost:8080/services/hello?wsdl).

![WSDL du service HelloService](Screenshot_20261207_102419.png)

Le WSDL décrit les opérations `SayHello` et `FindPerson`, ainsi que les champs du type `Person` utilisé dans la réponse.

## 2. Tests du service avec SoapUI

Nous importons le WSDL dans SoapUI pour générer les requêtes des deux opérations.

### SayHello

![Requête SayHello et réponse SOAP](Screenshot_20261207_102729.png)

Nous envoyons le prénom `Karim`. La réponse contient la salutation `Bonjour, Karim` dans l’élément `greeting`.

### FindPerson

![Requête FindPerson et réponse SOAP](Screenshot_20261207_102857.png)

Nous envoyons l’identifiant `P-777`. La réponse XML contient le même identifiant, le nom `Ada Lovelace` et l’âge `36`. JAXB convertit l’objet Java `Person` en XML.

## 3. Test avec le client Java

![Résultat de ClientDemo dans IntelliJ](Screenshot_20261207_102936.png)

Avec `Server` toujours lancé, nous exécutons `ClientDemo`. La console affiche `Bonjour, ClientJava` et `Ada Lovelace`. Le client se termine avec le code `0`.

## 4. Vérification de WS-Security

Nous arrêtons `Server`, lançons `SecureServer`, puis importons le [WSDL du service sécurisé](http://localhost:8080/services/hello-secure?wsdl) dans SoapUI.

### Requête sans jeton

![SOAP Fault sur le service sécurisé sans jeton](Screenshot_20261207_105115.png)

La requête `FindPerson` a un en-tête SOAP vide. Le serveur la refuse et renvoie une `SOAP Fault` de type `SecurityError`.

### Requête avec un UsernameToken

![Réponse du service sécurisé avec un en-tête WS-Security](Screenshot_20261207_110117.png)

Dans SoapUI, nous avons créé une configuration WS-Security sortante avec une entrée `Username` et le type `PasswordText`. Pour appliquer le jeton à la requête, nous avons utilisé **clic droit dans l’éditeur XML → Outgoing WSS → Student**. L’en-tête SOAP contient alors `wsse:Security`. Le service accepte la requête `FindPerson` pour `P-777` et renvoie `Ada Lovelace`, âgée de `36` ans.
