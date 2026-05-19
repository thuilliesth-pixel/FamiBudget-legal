---
title: Politique de confidentialité — FamiBudget
---

# Politique de confidentialité

**Dernière mise à jour : 1ᵉʳ août 2026**

FamiBudget est une application Android de gestion budgétaire pour
familles recomposées. Cette politique décrit quelles données sont
collectées, comment elles sont protégées, et tes droits en tant
qu'utilisateur. Elle est conforme au Règlement Général sur la
Protection des Données (RGPD, UE 2016/679).

## 1. Éditeur

**Éditeur** : Thomas Thuillier
**Contact** : thuillies.thomas@outlook.be
**Localisation** : Belgique

## 2. Principe général — données locales

L'écrasante majorité de tes données reste **stockée localement** sur
ton téléphone, dans une base SQLCipher chiffrée AES-256. La clé de
chiffrement est dérivée de ton **code PIN** via PBKDF2 et stockée dans
le **Keystore Android matériel** (hors d'atteinte des autres apps,
même rootées sous conditions).

Aucune donnée locale (dépenses, calendrier, personnes, allocations,
remboursements, photos de tickets) n'est transmise sans ton action
explicite.

## 3. Données stockées localement uniquement

- Profils des personnes de ton foyer (prénoms, dates de naissance,
  couleurs, photos optionnelles)
- Dépenses, catégories, paiements
- Calendrier de garde, événements, demandes de changement
- Allocations, pensions, remboursements
- Préférences d'apparence, notifications, sécurité

## 4. Données transmises vers nos serveurs (Supabase)

Selon les fonctionnalités que **tu actives explicitement** :

### 4.1 Synchronisation co-parentale (cercles E2E)

Quand tu invites un co-parent, vous formez un **cercle co-parental
chiffré de bout en bout**. Chaque modification (ops) est :
- chiffrée AES-256-GCM avec une clé partagée entre tes appareils et
  ceux du co-parent invité
- signée Ed25519 (preuve d'authenticité)
- stockée sur Supabase Postgres dans la table `sync_ops`

**Supabase ne peut pas déchiffrer ces données.** Le serveur ne voit que
des octets opaques.

### 4.2 Sauvegarde cloud zero-knowledge (Premium, optionnel)

Si tu actives la sauvegarde cloud :
- Un email te sert à recevoir un code à usage unique (OTP) par
  Supabase Auth
- Ta base de données est chiffrée localement AES-256-GCM avec une clé
  dérivée d'un **code de récupération que tu choisis** (PBKDF2-SHA256,
  600 000 itérations)
- Le blob chiffré est uploadé sur Supabase Storage
- **Ni FamiBudget, ni Supabase, ni nous-mêmes ne pouvons déchiffrer
  cette sauvegarde sans ton code de récupération.** Le code n'est
  jamais transmis.

### 4.3 Miroir entre appareils (linked device)

Si tu lies un second téléphone via QR code, un payload temporaire
(durée < 1 min) est uploadé sur Supabase Storage et chiffré
AES-256-GCM. Il est supprimé automatiquement dès que le second
téléphone l'a téléchargé.

### 4.4 Notifications push temps réel (FCM)

Pour propager les modifications en moins de 2 secondes entre
co-parents, nous utilisons **Firebase Cloud Messaging (FCM, Google)**
en mode "data-only". Le ping FCM ne contient **aucun contenu** : juste
un identifiant opaque de cercle (`circle_id_hex`) et le mot
`"shard"`. Le contenu reste chiffré sur Supabase.

Un identifiant FCM (`fcm_token`) et un identifiant dérivé de ton
appareil (`parent_id_hex`, dérivé via HKDF d'une seed locale jamais
transmise) sont stockés sur Supabase pour permettre de t'adresser le
ping.

## 5. Données que nous ne collectons jamais

- **Aucune publicité, aucun tracker, aucun analytics tiers**
  (pas de Firebase Analytics, pas de Crashlytics, pas de Google
  Analytics, pas de Facebook SDK, etc.)
- **Aucune télémétrie applicative** (ni performance, ni navigation,
  ni fonctionnalités utilisées)
- **Aucune donnée biométrique** : l'empreinte digitale ou le visage
  sont traités par Android directement, FamiBudget reçoit uniquement
  un "OK" / "KO"
- **Aucun accès aux contacts, photos, position, micro, etc.** sauf
  permissions techniques minimales (caméra pour scanner les QR codes
  d'invitation et de pairing)

## 6. Tiers utilisés

| Service | Rôle | Données transmises | Localisation |
|---|---|---|---|
| Supabase (PostgreSQL + Storage) | Backend de synchronisation | Données chiffrées E2E uniquement | UE (Francfort) |
| Firebase Cloud Messaging (Google) | Ping push temps réel | Token FCM + identifiants opaques | Mondial |

## 7. Conservation des données

- **Données locales** : conservées tant que l'app est installée. Le
  bouton "Réinitialiser l'application" (Réglages → Zone dangereuse)
  supprime tout définitivement.
- **Cercles co-parentaux** : conservés tant que le cercle est actif.
  À la rupture de liaison, les données distantes sont marquées
  obsolètes.
- **Sauvegardes cloud** : supprimées automatiquement si ton
  abonnement Premium expire et n'est pas renouvelé dans les **90
  jours** (purge quotidienne par Edge Function Supabase).
- **Token FCM** : supprimé automatiquement quand tu te déconnectes ou
  désinstalles l'app.

## 8. Tes droits (RGPD)

Tu peux à tout moment :
- **Accéder** à toutes tes données (elles sont sur ton téléphone,
  exportables au format `.fbg` chiffré)
- **Rectifier** : tu modifies directement dans l'app
- **Effacer** : "Réinitialiser l'application" supprime tout
  localement + via "Désactiver la sauvegarde cloud" tu purges les
  données distantes
- **Portabilité** : export `.fbg` (format documenté, AES-GCM-256)
- **Opposition** : refuse l'activation des fonctionnalités cloud
  (l'app reste 100 % fonctionnelle en mode local pur)
- **Réclamation** auprès de l'Autorité de protection des données
  belge : https://www.autoriteprotectiondonnees.be

Pour exercer ces droits ou poser une question :
**thuillies.thomas@outlook.be**

## 9. Sécurité

- Chiffrement local SQLCipher AES-256
- Chiffrement réseau TLS 1.3 (Supabase + FCM)
- Chiffrement E2E des cercles AES-256-GCM
- Signatures Ed25519 sur chaque modification
- Authentification PIN + biométrie matérielle Android
- Aucune clé de chiffrement n'est transmise à un serveur

## 10. Modifications de la politique

Toute modification importante sera annoncée :
- Via une notification dans l'app
- Avec affichage de la nouvelle version au prochain lancement

La date "Dernière mise à jour" en tête du document reflète la version
courante.

## 11. Enfants

FamiBudget n'est pas destinée aux enfants de moins de 13 ans. Les
profils enfants créés dans l'app sont créés par les parents et ne
constituent pas un compte utilisateur indépendant.