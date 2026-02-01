# 🏢 Refonte Infrastructure & Multimédia - MediaStream Solutions

**Type de projet :** Ingénierie Réseau & Gestion de Projet  
**Rôle :** Chargé d'affaires / Chef de projet  
**Équipe :** Ulrick Mailly, Harry Araux, Brice Bernardin  
**Client :** MediaStream Solutions (Secteur Agricole - La Réunion / Mayotte)

---

## 🎯 Objectifs du Projet

L'entreprise *MediaStream Solutions*, en pleine croissance (50 salariés, multi-sites), faisait face à une infrastructure vieillissante limitant sa productivité. La mission consistait à réaliser une refonte complète du système d'information.

**Les enjeux principaux :**
* **Performance :** Fluidifier les échanges de données entre le siège, les 5 magasins et la boutique de Mayotte.
* **Sécurité :** Protéger les données sensibles face aux cybermenaces croissantes.
* **Continuité de service :** Garantir un accès Internet permanent (haute disponibilité).
* **Modernisation :** Migration vers un nouvel opérateur (SFR) et intégration de solutions multimédias.

---

## 🛠️ Architecture et Matériel Déployé

La solution proposée repose sur une architecture robuste et redondante.

### 🔌 Équipements (Hardware)
* **Routeurs & Pare-feux :** Mise en place d'équipements de sécurité pour filtrer le trafic (ACL, NAT).
* **Commutateurs (Switches) :** Gestion de la segmentation réseau.
* **Stockage :** Utilisation de NAS pour la centralisation des données.
* **Connectivité WAN :**
    * Liaison **Fibre Optique** (Lien principal).
    * Liaison **4G** (Lien de secours/Failover) pour assurer la résilience.

### ⚙️ Configuration (Software & Logique)
* **Segmentation VLAN :** Création de réseaux virtuels pour isoler les services (Administration, Vente, Invités, etc.) et optimiser la bande passante.
* **QoS (Qualité de Service) :** Priorisation des flux critiques (VoIP, Multimédia).
* **Sécurité :** Durcissement des configurations et mise en place de stratégies de sauvegarde.

---

## ⚖️ Bilan du Projet

### ✅ Réussites
* **Résilience accrue :** L'architecture "Fibre + 4G" garantit que l'entreprise ne subit pas d'interruption d'activité en cas de panne du lien principal.
* **Sécurité renforcée :** La segmentation par VLAN et l'ajout de pare-feux limitent considérablement la surface d'attaque interne et externe.
* **Optimisation des flux :** La latence a été réduite grâce à une meilleure gestion du trafic réseau.

### ⚠️ Difficultés et Défis
* **Gestion de l'existant :** Migrer une infrastructure en production sans interrompre le travail des 50 collaborateurs a demandé une planification minutieuse.
* **Complexité Multi-sites :** L'intégration de la boutique de Mayotte dans le réseau global a nécessité une gestion spécifique des interconnexions (VPN/WAN).
* **Obsolescence :** La prise en compte du risque d'obsolescence rapide du matériel a imposé des choix stratégiques sur les investissements (CAPEX/OPEX).

---

## 💡 Ce que ce projet m'a apporté

En tant que **Chargé d'affaires** sur ce dossier, ce projet m'a permis de développer une vision transverse :

1.  **Gestion de Projet :** J'ai appris à coordonner une équipe technique (Architecte et Admin Réseau) et à traduire des besoins clients en solutions techniques chiffrées.
2.  **Vision Stratégique :** Comprendre qu'un réseau n'est pas juste un ensemble de câbles, mais un outil vital pour la rentabilité de l'entreprise (ROI de la fibre, coût de l'indisponibilité).
3.  **Compétence Technique :** Approfondissement des connaissances sur les architectures de haute disponibilité (Failover 4G) et la sécurité périmétrique.
