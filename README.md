**# Lab — ARP Spoofing \& MITM (Sniffing réseau)**



**## Objectif**

Démontrer une attaque Man-in-the-Middle (MITM) par ARP Spoofing, 

intercepter des identifiantss transmis en clair (HTTP), puis montrer 

une contre-mesure simple.



**## Architecture du lab**

\- \*\*Attaquant\*\* : Kali Linux (`192.168.1.129`)

\- \*\*Victime\*\* : PC hôte Windows (`192.168.1.2`)

\- \*\*Serveur cible\*\* : Metasploitable2 / DVWA (`192.168.1.131`)

\- Réseau isolé en mode \*\*Host-only\*\* (VMware)



**##  Outils utilisés**

\- Wireshark (capture et analyse de paquets)

\- arpspoof (dsniff) — ARP Spoofing

\- DVWA (Damn Vulnerable Web Application)



**##  Déroulement:**



**### 1. Sniffing simple (sans attaque)**

Connexion à DVWA en HTTP, capture Wireshark : le login/mot de passe 

apparaît en clair.

`screenshots/01-http-password-clair.png`



**### 2. ARP Spoofing**

```bash

echo 1 | sudo tee /proc/sys/net/ipv4/ip\_forward

sudo arpspoof -i eth0 -t 192.168.1.2 192.168.1.131

sudo arpspoof -i eth0 -t 192.168.1.131 192.168.1.2

```

Vérification : la table ARP de la victime associe désormais l'IP du 

serveur à l'adresse MAC de l'attaquant.

`screenshots/02-arp-spoofing-reussi.png`



**### 3. Interception du trafic (MITM)**

Le trafic entre la victime et le serveur transite désormais par Kali.

&#x20;`screenshots/03-mitm-capture-trafic.png`



**### 4. Lecture des identifiants en clair**

Même en tant que tiers non autorisé, l'attaquant lit le login et le 

mot de passe transmis en HTTP.

&#x20;`screenshots/04-mitm-password-clair.png`



**### 5. Contre-mesure : entrée ARP statique**

arp -s 192.168.1.131 00-0c-29-fa-dd-2a

Une entrée ARP statique empêche la mise à jour de l'association IP/MAC 

par de fausses réponses ARP, bloquant ainsi l'attaque.

&#x20;`screenshots/05-defense-arp-statique.png`



**## Conclusion**

Le protocole ARP ne comporte aucune authentification : n'importe quelle 

machine peut annoncer une fausse correspondance IP↔MAC. La meilleure 

protection reste le chiffrement de bout en bout (HTTPS) : même si le 

trafic est intercepté, les données restent illisibles sans la clé de 

déchiffrement. Des mécanismes comme Dynamic ARP Inspection (DAI) sur 

les switches ou des entrées ARP statiques offrent une protection 

complémentaire.



**## Avertissement**

Lab réalisé uniquement dans un environnement virtuel isolé, à des fins 

pédagogiques.

