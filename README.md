
# Atelier Sécurité des Endpoints et Supervision SIEM/EDR
## Wazuh – AWS Learner Lab (Linux & Windows)

## Présentation du projet
Ce projet présente la mise en œuvre d’une plateforme de supervision et de protection
de la sécurité des endpoints basée sur Wazuh, combinant les approches :
- SIEM (Security Information and Event Management)
- EDR (Endpoint Detection and Response)

Le déploiement est réalisé sur AWS Learner Lab, dans un environnement Cloud
multi-OS (Linux & Windows).



## Objectifs
- Déployer une architecture SIEM/EDR fonctionnelle
- Superviser des endpoints Linux et Windows
- Générer et analyser des événements de sécurité réels
- Illustrer les concepts SOC, IAM et Threat Hunting


## Architecture
- 1 serveur Wazuh All-in-One (Ubuntu 22.04)
- 1 client Linux (Ubuntu)
- 1 client Windows Server
- 1 VPC AWS sécurisé avec Security Groups


## Technologies utilisées
- AWS EC2 / VPC / Security Groups
- Wazuh 4.x
- Ubuntu 22.04
- Windows Server

## Étapes principales
1. Création des instances EC2
2. Installation Wazuh All-in-One
3. Enrôlement des agents Linux et Windows
4. Configuration des ports et communications
5. Génération d’événements SIEM et EDR
6. Analyse via le dashboard Wazuh



## Scénarios de démonstration
### Linux
- Tentatives SSH échouées
- Élévation de privilèges
- Modification de fichiers sensibles (FIM)

### Windows
- Échecs de login RDP
- Création d’utilisateur local
- Analyse EDR avec Sysmon

### Rapport et démonstration

L’ensemble du projet, incluant :

  le rapport détaillé

  la vidéo de démonstration

##  Informations académiques
- **Étudiant** : Imane NAJIB  
- **Encadrant** : Prof. Azeddine KHIAT  
- **Année universitaire** : 2025/2026  
- **Filière** : GLSID

