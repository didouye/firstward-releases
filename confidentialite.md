---
title: Politique de confidentialité — Firstward
lang: fr
permalink: /confidentialite/
---

# Politique de confidentialité de Firstward

*Version bêta — dernière mise à jour : 8 décembre 2026* · [English version](/privacy/)

Firstward est un secrétaire personnel qui fonctionne **sur votre Mac**. Il lit les sources que vous connectez (emails, agenda, Slack, réunions) pour en tirer des tâches. Ce principe guide toute cette politique : **vos contenus restent sur vos appareils**. Nous, l'éditeur, ne les recevons pas.

## 1. Qui sommes-nous

Firstward est édité par **AppInS**, société par actions simplifiée (SAS), 83 avenue des Deux Châteaux, 77600 Guermantes, France, SIREN 882 808 751 (« nous »).
Contact pour toute question sur vos données : **privacy@firstward.app**.

## 2. Ce qui reste sur vos appareils (et que nous ne voyons jamais)

Les données suivantes sont traitées **uniquement sur votre Mac**, dans une base de données chiffrée dont la clé est rangée dans le trousseau macOS :

- les emails, événements d'agenda et messages Slack que vous choisissez de connecter ;
- l'audio de vos réunions et leurs transcriptions (l'audio est chiffré, puis supprimé par défaut après transcription) ;
- vos tâches, notes, résumés et réglages ;
- les identifiants de connexion à vos comptes (rangés dans le trousseau macOS).

L'intelligence artificielle (modèles de langage, transcription) fonctionne **localement**, sur votre Mac.

**Synchronisation avec l'iPhone.** Le Mac et l'iPhone communiquent soit directement sur votre réseau local, soit via une boîte aux lettres dans **votre propre iCloud** (base privée CloudKit d'Apple). Les données sont **chiffrées de bout en bout** avec une clé créée lors de l'appairage : ni Apple ni nous ne pouvons les lire.

## 3. Services que vous connectez avec vos propres comptes

Firstward se connecte, à votre demande et avec vos propres identifiants, à :

- **Google (Gmail, Google Agenda)** ;
- **Slack** ;
- **votre fournisseur de messagerie** (IMAP) ;
- **Calendrier d'Apple** (via les autorisations de macOS).

Les données reçues de ces services sont traitées sur votre Mac, jamais transmises à nos serveurs. Vous pouvez déconnecter un service à tout moment dans les réglages ; les jetons d'accès sont alors supprimés.

**Données Google.** L'utilisation et le transfert, par Firstward, des informations reçues des API Google respectent la [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), y compris les exigences d'usage limité (*Limited Use*). Ces données servent uniquement à afficher et à organiser vos tâches dans Firstward ; elles ne sont ni vendues, ni utilisées à des fins publicitaires, ni utilisées pour entraîner des modèles d'IA généralistes, ni lues par des humains, sauf avec votre accord explicite pour un diagnostic que vous demandez.

**Repli vers une IA en ligne (facultatif).** Si vous l'activez, catégorie par catégorie, Firstward peut envoyer un contenu à **Anthropic (Claude)** avec **votre propre clé d'API**, lorsque le modèle local ne suffit pas. L'envoi se fait directement de votre Mac vers Anthropic, sous votre contrat avec Anthropic ; il ne passe pas par nous. Chaque envoi est signalé et inscrit dans le journal local des sorties, consultable dans l'app. Ce repli est désactivé par défaut.

## 4. Ce que nous recevons

Nous recevons uniquement des informations **techniques, sans aucun contenu** (jamais de texte de tâche, d'email, de message ou de transcription) :

| Donnée | Finalité | Prestataire | Base légale |
|---|---|---|---|
| Statistiques d'usage anonymisées (écrans ouverts, fonctions utilisées, durées, nombres) | Améliorer le produit | TelemetryDeck (UE) | Consentement, modifiable à tout moment |
| Rapports de plantage (trace technique, modèle de Mac, version de macOS et de l'app) | Corriger les bugs | Sentry | Consentement, modifiable à tout moment |
| Adresse email d'invitation à la bêta | Gérer la bêta (TestFlight) | Apple | Exécution du programme bêta |
| Échanges de support | Vous aider | Discord, email | Intérêt légitime |
| Diagnostic que vous choisissez d'envoyer | Résoudre votre problème | — | Consentement, à chaque envoi |

Les statistiques et rapports de plantage sont filtrés **sur votre appareil, avant tout envoi**, pour en retirer tout contenu et tout identifiant direct. Vous pouvez les désactiver dans les réglages de Firstward ; ce choix vous est proposé dès l'installation.

**Téléchargements techniques.** Pour fonctionner, Firstward télécharge ses mises à jour depuis GitHub et ses modèles d'IA depuis Hugging Face. Comme pour tout téléchargement, ces services voient votre adresse IP ; aucune donnée personnelle ne leur est envoyée.

## 5. Durées de conservation

- Données sur vos appareils : aussi longtemps que vous le décidez ; les supprimer ou désinstaller Firstward les efface.
- Statistiques d'usage et rapports de plantage : 13 mois au maximum.
- Données de la bêta (email d'invitation, échanges de support) : jusqu'à la fin de la bêta, puis 3 mois.

## 6. Enregistrement des réunions

Firstward peut enregistrer et transcrire vos réunions, **jamais en silence** : un indicateur reste visible et un message d'information des participants vous est proposé. **Vous êtes responsable d'informer les participants et d'obtenir leur accord** lorsque la loi l'exige. L'audio et les transcriptions restent sur votre Mac.

## 7. Vos droits

Conformément au RGPD, vous disposez d'un droit d'accès, de rectification, d'effacement, de limitation, d'opposition et de portabilité sur les données que nous détenons (section 4). Écrivez-nous à **privacy@firstward.app**. Les données de la section 2 sont sur vos appareils et sous votre seul contrôle.

Vous pouvez introduire une réclamation auprès de la **CNIL** ([cnil.fr](https://www.cnil.fr)).

## 8. Transferts hors de l'Union européenne

Certains prestataires (Sentry, Apple, Discord, Anthropic si vous activez le repli) peuvent traiter des données hors de l'UE. Ces transferts sont encadrés par les clauses contractuelles types de la Commission européenne ou par le cadre de protection des données UE–États-Unis.

## 9. Mineurs

Firstward n'est pas destiné aux personnes de moins de 15 ans.

## 10. Modifications

Nous vous informerons dans l'app de toute modification importante de cette politique.
