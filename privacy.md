# Politique de confidentialité — OutNow

**Dernière mise à jour : 20 mai 2026**

---

## 1. Qui sommes-nous ?

OutNow est une application iOS développée et exploitée par :

**Samuel Coujaty**
Contact RGPD : [sam22072003@gmail.com](mailto:sam22072003@gmail.com)

En tant que personne physique développant cette application, Samuel Coujaty est responsable du traitement de vos données personnelles au sens du Règlement Général sur la Protection des Données (RGPD).

---

## 2. Ce que OutNow collecte et pourquoi

### 2.1 Données de compte

Lors de la création de votre compte, nous collectons :

- **Adresse e-mail** — pour l'authentification et la communication liée au compte
- **Nom d'utilisateur** — affiché sur votre profil et visible de vos amis
- **Mot de passe** — stocké sous forme chiffrée (hash), jamais en clair

**Base légale :** Exécution du contrat (art. 6.1.b RGPD) — sans ces données, l'app ne peut pas fonctionner.

### 2.2 Données de localisation

Lorsque vous utilisez OutNow, nous accédons à votre **position géographique approximative** (GPS du téléphone) pour :

- Calculer la distance entre vous et les sorties proposées
- Alimenter la Roulette (suggestions d'activités à proximité)
- Afficher les événements sur la carte

L'accès à la localisation est demandé **uniquement quand l'app est ouverte** (mode « En cours d'utilisation » / *When In Use* — iOS). Nous n'accédons pas à votre position en arrière-plan.

Votre position n'est **pas stockée sur nos serveurs**. Elle est utilisée uniquement en temps réel sur votre appareil pour les calculs de distance et les recherches locales.

**Base légale :** Consentement (art. 6.1.a RGPD) — vous pouvez refuser via les réglages iOS sans perdre l'accès à l'app.

### 2.3 Données d'activité dans l'app

Les actions que vous réalisez dans OutNow sont enregistrées et associées à votre compte :

- **Likes, dislikes, « fait »** — les sorties que vous aimez, ignorez ou avez faites
- **Avis et notes** — les évaluations (1 à 5 étoiles) et commentaires que vous publiez sur des sorties
- **Swipes en groupe** — vos votes dans un groupe lors d'une session de découverte collective
- **Groupes** — les groupes que vous créez ou rejoignez, les membres invités
- **Messages de chat** — les messages échangés dans les groupes OutNow
- **Requêtes d'amis et liste d'amis** — les connexions sociales que vous initiez ou acceptez

**Base légale :** Exécution du contrat (art. 6.1.b RGPD) — ces données constituent le cœur du service.

### 2.4 Token de notification push

Si vous acceptez les notifications push (fonctionnalité en cours d'activation), nous enregistrons un **identifiant technique de votre appareil** (token APNs fourni par Apple) pour vous envoyer des alertes liées à vos groupes et amis.

Vous pouvez révoquer cette autorisation à tout moment dans les réglages iOS (Réglages > Notifications > OutNow).

**Base légale :** Consentement (art. 6.1.a RGPD).

---

## 3. Ce que OutNow ne fait PAS

- **Pas de publicité ciblée** : OutNow ne diffuse aucune publicité et ne vend aucune donnée à des annonceurs.
- **Pas d'analytics comportementaux** : Nous n'utilisons aucun SDK de tracking (Google Analytics, Firebase Analytics, Mixpanel, Amplitude, etc.).
- **Pas de suivi inter-applications** : OutNow ne demande pas l'autorisation de suivi (ATT) et n'utilise pas l'identifiant publicitaire Apple (IDFA).
- **Pas d'accès à votre caméra, micro ou contacts** : OutNow n'accède qu'à la localisation et aux notifications (avec votre accord).

---

## 4. Avec qui partageons-nous vos données ?

OutNow utilise les sous-traitants suivants :

### 4.1 Supabase

**Rôle :** Hébergement de la base de données, authentification, temps réel.  
**Données transmises :** Données de compte, activité, groupes, avis, messages de chat, tokens push.  
**Hébergement :** Région AWS à déterminer — [voir dashboard Supabase]. Les données peuvent être hébergées dans l'Union Européenne ou aux États-Unis selon la configuration du projet.  
**Confidentialité :** [Politique de confidentialité Supabase](https://supabase.com/privacy)

> **Note :** Si vos données sont hébergées hors UE (États-Unis), le transfert repose sur les clauses contractuelles types (CCT) de la Commission Européenne, que Supabase s'engage à respecter.

### 4.2 OpenAgenda

**Rôle :** Fournisseur du catalogue d'événements culturels (concerts, expos, soirées, etc.).  
**Données transmises :** Requêtes de recherche d'événements (zone géographique, catégories). Aucune donnée personnelle identifiante n'est transmise à OpenAgenda.  
**Confidentialité :** [Politique de confidentialité OpenAgenda](https://openagenda.com/fr/privacy)

### 4.3 Apple MapKit & Apple APIs

**Rôle :** Affichage de la carte et recherche de lieux à proximité (Roulette).  
**Données transmises :** Requêtes de recherche locale (type de lieu, coordonnées approximatives). Traitées par Apple selon sa propre politique.  
**Confidentialité :** [Politique de confidentialité Apple](https://www.apple.com/fr/legal/privacy/)

### 4.4 Wikimedia (Wikidata / Wikipedia)

**Rôle :** Enrichissement des fiches de lieux permanents (description, images).  
**Données transmises :** Requêtes publiques anonymes (identifiants de lieux, noms). Aucune donnée personnelle transmise.

---

## 5. Durée de conservation

| Donnée | Durée de conservation |
|---|---|
| Données de compte (email, username) | Jusqu'à suppression du compte |
| Likes, dislikes, « fait » | Jusqu'à suppression du compte |
| Avis et notes | Jusqu'à suppression du compte (ou de l'avis individuellement) |
| Messages de chat de groupe | Jusqu'à suppression du groupe ou du compte |
| Données d'amis et groupes | Jusqu'à suppression du compte |
| Token push | Supprimé à la désinscription aux notifications ou à la suppression du compte |
| Logs serveur (Supabase) | Selon la politique de Supabase (généralement 30 jours) |

---

## 6. Vos droits (RGPD)

Conformément au RGPD, vous disposez des droits suivants :

- **Droit d'accès** : obtenir une copie de vos données personnelles
- **Droit de rectification** : corriger des données inexactes (username, email)
- **Droit à l'effacement** : demander la suppression de votre compte et de vos données
- **Droit à la portabilité** : recevoir vos données dans un format lisible par machine
- **Droit d'opposition** : vous opposer à certains traitements
- **Droit de retrait du consentement** : révoquer à tout moment vos consentements (localisation, notifications)

**Pour exercer vos droits**, contactez-nous à : [sam22072003@gmail.com](mailto:sam22072003@gmail.com)

Nous nous engageons à répondre dans un délai de **30 jours**.

Vous pouvez également adresser une réclamation à la **CNIL** : [www.cnil.fr](https://www.cnil.fr)

### Suppression de compte

Vous pouvez demander la suppression de votre compte et de l'ensemble de vos données en envoyant un e-mail à [sam22072003@gmail.com](mailto:sam22072003@gmail.com) avec l'objet **« Suppression de compte OutNow »**.

> **Note :** Apple exige que les apps proposant la création de compte offrent également un mécanisme de suppression de compte directement dans l'app. Cette fonctionnalité sera disponible dans l'app avant la soumission sur l'App Store.

---

## 7. Sécurité des données

Nous mettons en œuvre les mesures suivantes pour protéger vos données :

- **Mots de passe** : jamais stockés en clair, hashés côté serveur (Supabase Auth)
- **Tokens d'authentification** : stockés dans le Keychain iOS (enclave sécurisée d'Apple), jamais en clair dans les préférences de l'app
- **Communications réseau** : chiffrées en TLS (HTTPS uniquement — pas de HTTP)
- **Accès base de données** : contrôlé par des politiques de sécurité au niveau des lignes (Row Level Security, Supabase)

---

## 8. Âge minimum

OutNow est destiné aux personnes **âgées de 15 ans et plus**. Conformément à la législation française, le traitement des données personnelles des mineurs de moins de 15 ans nécessite l'autorisation parentale.

Si vous avez connaissance qu'un mineur de moins de 15 ans a créé un compte sans autorisation parentale, contactez-nous à [sam22072003@gmail.com](mailto:sam22072003@gmail.com) pour supprimer le compte.

---

## 9. Modifications de cette politique

En cas de modification substantielle de cette politique, vous serez notifié via l'application ou par e-mail. La date de dernière mise à jour est indiquée en haut de ce document.

---

## 10. Contact

Pour toute question relative à cette politique ou au traitement de vos données :

**Samuel Coujaty**
[sam22072003@gmail.com](mailto:sam22072003@gmail.com)
