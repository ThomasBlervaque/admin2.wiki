# Identification des biens à proteger
* Les données stockées dans le système DNS
    * SOA et Resolvers
    * Name Servers et Resource Records
* Les utiilisateurs de l'entreprise qui accèdent l'internet

# Identification des menaces et risques associés
## Menaces
* L'attaque d'amplification de DNS
    * Une forme de DDoS (Distributed Denial of Service) qui cible et surcharge un système DNS publique par le trafic de réponse
* DNS Spoofing
    * Cache Poisoning
        * L'injection des fausses données dans le cache d'un resolveur DNS pour rediriger les users vers les machines frauduleuses
    * ID Spoofing
        * L'insertion de l'attaquant entre le client et le serveur pour rediriger les users vers des faux sites afin de recuperer leurs informations
* DNS Tunneling
   * L'exploitation du protocol DNS pour passer (tunnel en anglais) le malware par un modèle client-server pour contrôler et gérer le serveur DNS et ses services

## Risques
* Perte de disponibilités des services DNS [DDoS / DNS Amplification]
* Corruption des données [Cache Poisoning]
* Risques à la confidentialité des données des users [DNS Tunneling / ID Spoofing]

# Contre-mésures des risques identifiés

Lui 

# Tableau Recapitulatif
| Menace                   | Probabilité | Impact | Estimation du risque | Contre-mesure |
|--------------------------|-------------|--------|----------------------|---------------|
| Cache Poisoning          | +++         | ++     | Important            |               |
| DDoS (DNS Amplification) | +++         | +++    | Important            |               |
| ID Spoofing              | ++          | ++     | Moyen                |               |
| DNS Tunneling            | +           | ++     | Moyen                |               |

# Bibliotheque
1. Violino, B. (2022, 3 mars). The 5 big DNS attacks and how to mitigate them. Network World. https://www.networkworld.com/article/3409719/worst-dns-attacks-and-how-to-mitigate-them.html
2. EPHEC Moodle : se connecter sur le site. (s. d.). https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76304
3. EPHEC Moodle : se connecter sur le site. (s. d.-b). https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76305