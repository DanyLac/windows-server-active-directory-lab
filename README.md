# 🖥️ Windows Server & Active Directory Lab

![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2.22-blue)
![Windows Server](https://img.shields.io/badge/Windows_Server-2022-blue)
![Windows Client](https://img.shields.io/badge/Windows_11-Client-blue)
![Status](https://img.shields.io/badge/Status-In_Progress-orange)

## 📌 Présentation du projet

Ce projet consiste à concevoir un laboratoire informatique virtualisé à l'aide de **Oracle VirtualBox**, afin de découvrir, apprendre et mettre en pratique l'administration d'un environnement Windows Server et Active Directory.

L'objectif est de reproduire un environnement informatique d'entreprise comprenant un serveur et un poste client.

Ce laboratoire me permettra de développer mes compétences en administration système et réseau, notamment dans la gestion des utilisateurs, des ordinateurs et des stratégies de groupe.

## 🎯 Objectifs pédagogiques

- Découvrir l'administration de Windows Server 2022.
- Installer et configurer Active Directory Domain Services (AD DS).
- Créer et gérer un domaine Windows.
- Administrer les utilisateurs et les groupes.
- Intégrer un poste client Windows au domaine.
- Découvrir les stratégies de groupe (GPO).
- Comprendre les bases de la gestion d'un réseau d'entreprise.

## 🏗️ Architecture du laboratoire

Le laboratoire est composé de deux machines virtuelles :

| Machine | Système d'exploitation | Rôle |
|---|---|---|
| SRV-AD01 | Windows Server 2022 | Futur contrôleur de domaine |
| PC-CLIENT01 | Windows 11 | Poste client |

### Configuration matérielle

| Ressource | Configuration |
|---|---|
| Hyperviseur | Oracle VirtualBox 7.2.22 |
| Mémoire vive | 4 Go par machine |
| Processeurs | 2 par machine |
| Stockage virtuel | 20 Go par machine |
| Réseau actuel | NAT |
| Architecture | 64 bits |

## 📚 Suivi des missions

### ✅ Mission 01 — Préparation de l'environnement

- Installation de VirtualBox 7.2.22.
- Création de la VM `SRV-AD01`.
- Création de la VM `PC-CLIENT01`.
- Attribution des ressources matérielles.
- Association des fichiers ISO.
- Configuration réseau initiale en NAT.

### ✅ Mission 02 — Installation de Windows Server 2022

- Installation de Windows Server 2022 Standard Evaluation.
- Version : 21H2.
- Architecture : 64 bits.
- Installation de l'interface graphique.
- Vérification du Gestionnaire de serveur.
- Renommage de la machine en `SRV-AD01`.

#### Captures d'écran

**Gestionnaire de serveur**

![Gestionnaire de serveur](https://github.com/user-attachments/assets/ce5674b6-d0ed-4e03-815c-8b9a40c7e883)

**Informations système**

![Informations système](https://github.com/user-attachments/assets/30776ab4-3e59-4f84-a0ba-629213d92d36)

✅ Mission 03 — Installation de Windows 11

Installation de Windows 11 sur PC-CLIENT01.

Édition : Windows 11 Professionnel.

Version : 26H2.

Build : 26300.9457.

Architecture : 64 bits.

Mémoire vive : 4 Go.

Configuration initiale du poste client.

Vérification du bon fonctionnement de Windows.

Captures d'écran
Informations système — PC-CLIENT01
<img width="1056" height="786" alt="image" src="https://github.com/user-attachments/assets/1b4e15c1-8017-4096-a465-49f9c7ce7dca" />
<img width="1128" height="769" alt="image" src="https://github.com/user-attachments/assets/fc88e3a5-f797-4442-a020-c2097a75c45a" />



### 🔜 Missions suivantes

- Configuration du réseau local virtuel.
- Configuration des adresses IP.
- Installation du rôle Active Directory Domain Services.
- Création du domaine.
- Configuration du DNS.
- Intégration du poste client au domaine.
- Création des utilisateurs et des groupes.
- Mise en place des stratégies de groupe (GPO).

## 🛠️ Technologies utilisées

- Oracle VirtualBox 7.2.22
- Windows Server 2022 Standard Evaluation
- Windows 11
- Active Directory Domain Services (objectif du laboratoire)
- DNS
- Group Policy Objects (GPO)

## 📈 État du projet

Le laboratoire est actuellement en cours de construction.

Chaque mission est documentée progressivement avec les configurations réalisées et des captures d'écran afin de conserver une trace du travail effectué.

---

**Projet personnel d'apprentissage — Administration systèmes et réseaux.**

