# Assistant Certificat RDS

Renouvelez le certificat wildcard de votre serveur **Bureau à distance (Remote Desktop Services)** en dix étapes guidées, **client web HTML5 compris**, sans OpenSSL ni ligne de commande.

Logiciel gratuit édité par **[SCOPI](https://scopi.fr)**, coopérative informatique pour les écoles et les PME (Mitry-Mory). Ce dépôt ne contient que les versions à télécharger.

Présentation complète : **[scopi.fr/logiciels/assistant-certificat-rds](https://scopi.fr/logiciels/assistant-certificat-rds)**

## Télécharger

➡️ **[Dernière version : `RdsCertWizard.exe`](../../releases/latest/download/RdsCertWizard.exe)** — un seul fichier, sans installation.

L'exécutable est **signé numériquement par SCOPI** (Azure Artifact Signing, horodaté). Avant de le lancer, vérifiez dans *Propriétés → Signatures numériques* que le signataire est bien **SCOPI**.

## Pourquoi cet outil

Après un renouvellement, le portail RD Web affiche le bon certificat, mais les utilisateurs du client web ne peuvent plus lancer leurs applications : *« certificat d'authentification serveur inattendu »*. Le certificat est en réalité attendu à cinq endroits, et la Passerelle garde l'ancien tant qu'elle n'est pas redémarrée.

L'assistant enchaîne toutes les étapes dans le bon ordre :

1. Vérification du serveur
2. Demande de certificat (CSR) et clé privée
3. Fichier PFX, après contrôle de la clé et de la chaîne
4. Installation dans le magasin de l'ordinateur
5. Rôles RDS : Passerelle, Accès Web, Broker
6. Écouteur RDP de l'hôte de session
7. Client web HTML5
8. Liaison HTTPS d'IIS
9. Redémarrage de la Passerelle, en dernier
10. Vérification finale, jusqu'au certificat réellement présenté sur le réseau

Chaque étape affiche aussi la méthode manuelle équivalente, et toute l'intervention est tracée dans un journal sur le serveur.

## Prérequis

- Windows Server 2016 ou plus récent, .NET Framework 4.8
- Déploiement RDS **sur un seul serveur**, avec Service Broker
- Certificat RSA, clé privée non chiffrée

## Licence

Gratuit, y compris pour un usage professionnel et pour administrer les serveurs de vos clients. Logiciel propriétaire : redistribution, revente et modification sur autorisation écrite de SCOPI ([contact@scopi.fr](mailto:contact@scopi.fr)). Le contrat complet est dans [LICENCE.txt](LICENCE.txt) ; il est présenté au premier lancement.

Le logiciel est fourni sans garantie : il modifie la configuration du serveur et redémarre la Passerelle. Testez-le d'abord hors production et disposez d'une sauvegarde.

---

Microsoft, Windows et Remote Desktop Services sont des marques du groupe Microsoft. Ce logiciel n'est ni édité ni approuvé par Microsoft.
