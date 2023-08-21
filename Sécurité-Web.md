# Identification des biens à proteger
* La disponibilité des sites web de l'entreprise
* Les informations sensibles stockées dans la base de données
* La connexion avec les users

# Identification des menaces et risques associés
## OWASP Top 10
Basée l'information du rapport 2021 du site OWASP, nous pouvons rétrouver le Top 10 du 2021:
* A01 Broken Access Control
    * Les permissions données aux users sont mal configurées, qui permet à la base l'accès, l'exposition, et la modification des comptes d'autres users.
* A02 Cryptographic Failures (Sensitive Data Exposure)
    * Les données sensibles (e.g. mots de passe, informations bancaires) sont exposées de manière non sécurisée.
* A03 Injection
    * Une donnée non fiable est envoyée à un interpréteur ccomme un élément d'une commande ou requête, qui permet le pirate d'envoyer des commandes et requêtes depuis cet interpréteur. (e.g. injection SQL ou LDAP)
* A04 Insecure Design
    * Une grande catégorie qui represente des différents faillités sur le design et l'architecture du code.
* A05 Security Misconfiguration
    * L'utilisation des configurations par défaut non sécurisées, incomplètes, ou non mises à jour.
* A06 Vulnerable and Outdated Components
    * L'utilisation des components ou des outils par défaut non sécurisées, incomplètes, ou non mises à jour. Ça considere aussi la manque de check des vulnérabilités des components utilisées.
* A07 Identification and Authentication Failures (Broken Authentication)
    * L'usurpation de l'identité d'un ou plusieurs comptes par une mauvaise implémentation du système d'authentification.
* A08 Software and Data Integrity Failures
    * La manque du protection des softwares et des données contre la faillité d'intégrité. Par exemple, une application est dépendant aux librairies et packages venant des sources et des repositoires non-fiables. Il permet le potentiel d'accès non-autorisée, du code malicieux, ou bien une panne complète du système.
* A09 Security Logging and Monitoring Failures (Insufficient Logging and Monitoring)
    * La plupart des études de failles montrent que la détection de ces failles peut prendre au moins 200 jours. La chance d'exploitation devient plus grand pour chaque jour que le système est laissé à l'abandon.
* A10 Server-Side Request Forgery
    * L'application fetch à distance un source sans validation de son URL. Ça permet le pirate de forcer l'application d'envoyer une requête customisé à un destination inattendu, malgré les systèmes déjà implémentés.

## Menaces additionelles
* Attaques XSS
* DDoS
* Man-in-the-middle
 
# Contre-mésures des risques identifiés


# Bibliographie
1. OWASP Top Ten | OWASP Foundation. (s. d.). https://owasp.org/www-project-top-ten/
2. EPHEC Moodle : se connecter sur le site. (s. d.-c). https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76393
3. EPHEC Moodle : se connecter sur le site. (s. d.-d). https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76394
4. OWASP Enterprise Security API (ESAPI) | OWASP Foundation. (s. d.). https://owasp.org/www-project-enterprise-security-api/
5. Server Side Request Forgery Prevention - OWASP Cheat Sheet Series. (s. d.). https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
