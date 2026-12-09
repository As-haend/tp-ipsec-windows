# TP IPsec entre deux Windows

TP du module **Sécurité des échanges** (ESEO Angers, 5ᵉ année Cloud, Systèmes & Sécurité, novembre 2026).

[![Démo interactive](https://img.shields.io/badge/D%C3%A9mo_interactive-ouvrir-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://as-haend.github.io/tp-ipsec-windows/)

Clique sur les composants et lance les scénarios animés.

## Architecture

![Architecture](docs/architecture.png)

## Objectif

Protéger les échanges entre un Windows Server 2022 (site web IIS) et un client Windows 10 avec IPsec, en appliquant trois politiques différentes : **AH** pour le ping, **ESP** pour le web, **rien** pour Internet.

## Ce que j'ai mis en place

- Réseau privé host-only entre les deux VM (plus une carte NAT pour Internet).
- Site IIS sur le serveur avec une page « confidentielle ».
- Deux règles IPsec identiques sur les deux machines, créées avec `netsh advfirewall consec` :
  - **R1** : ICMP → **AH** HMAC-SHA256 (intégrité, contenu lisible) ;
  - **R2** : TCP 80 → **ESP** AES-256 / SHA-256 (chiffrement).
- Authentification IKE par **clé prépartagée**, IPsec exigé dans les deux sens.

Commandes : [`commandes.md`](commandes.md).

## Résultats (captures Wireshark)

- **Avant IPsec** : ping et page « confidentiel » lisibles.
- **IKE** : 6 messages Main Mode (phase 1) puis 4 Quick Mode (phase 2).
- **AH** : en-tête avec SPI et numéro de séquence, le ping reste lisible.
- **ESP** : contenu illisible, deux SPI différents (une SA par sens).
- **SA actives** affichées avec `netsh advfirewall monitor show qmsa`.

## Le blocage principal, et sa solution

Pendant longtemps, IPsec ne s'appliquait pas : le **pare-feu Windows du serveur était désactivé**. Or, sous Windows, les règles IPsec font partie du pare-feu : quand il est éteint, elles sont ignorées. Je l'ai réactivé et tout a fonctionné.

## Ce que j'ai appris

- La différence entre AH (intégrité) et ESP (confidentialité + intégrité).
- Le rôle de la SPD (les règles) et de la SAD (les associations actives), et le fonctionnement d'IKE en deux phases.
- Pourquoi une SA est à sens unique, d'où deux SPI.
- Les limites : configuration symétrique et complexe, AH incompatible avec le NAT.
