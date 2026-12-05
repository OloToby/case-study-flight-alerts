# Étude de cas : alertes d'ouverture de réservation de vols

[English version](README.md)

Un service événementiel et serverless qui détectait l'ouverture des réservations de vols charters et prévenait des abonnés payants par e-mail et SMS. **Le service est terminé.** Ce dépôt documente la conception ; le code source est privé.

## Le problème

Les places pouvaient partir très vite après l'ouverture, et le site de réservation n'envoyait aucune notification. Ce site échappait à mon contrôle : ni contrat d'API, ni webhook.

## Contraintes

- Détecter une ouverture en quelques minutes, jour et nuit, sans serveur à maintenir.
- Ne jamais alerter à tort : un seul faux message envoyé à tous détruit la confiance.
- Ne jamais envoyer deux fois la même alerte à la même personne.
- Encaisser un paiement unique en ligne, même si l'acheteur ferme l'onglet.

## Architecture

```mermaid
flowchart LR
  C((Cron, chaque minute)) --> W[Worker : détection]
  S[Site de réservation] --> W
  W --> K[(KV : machine à états)]
  W --> Q[[File]]
  Q --> F[Consommateur : 50 abonnés par page]
  F --> D[(D1 : abonnés, journal d'envoi)]
  F --> M[Fournisseurs e-mail et SMS]
  F -. échec répété .-> X[[File des messages morts]]
  P[Webhook de paiement] --> D
```

## Décisions et compromis

| Décision | Apport | Coût | Alternative |
|---|---|---|---|
| Workers serverless avec cron | Aucun serveur, planification intégrée | Lié à la plateforme, précision à la minute | Une petite VM avec une boucle |
| Deux indices indépendants, confirmés sur des contrôles consécutifs | Beaucoup moins de fausses alertes | Une à deux minutes de délai en plus | Alerter au premier changement |
| Machine à états explicite (fermé, surveillance, pré-ouverture, notifié) | Comportement prévisible, réarmement sûr | Plus d'états à tester | Un simple drapeau « déjà envoyé » |
| File avec diffusion paginée | Une panne touche une page, pas tout l'envoi | Asynchrone, plus difficile à tracer | Une boucle qui envoie à tous |
| Journal d'envoi avec clé unique par alerte, abonné et canal | Les rejeux ne créent pas de doublons | Une écriture de plus par message | Compter sur une livraison unique de la file |
| Paiement validé par le retour navigateur et par webhook signé, de façon idempotente | Fermer l'onglet ne perd pas la commande | Deux chemins à garder cohérents | Retour navigateur seul |

## Fiabilité et sécurité

- E-mails relancés avec des délais croissants ; reprises de la file, puis file des messages morts avec alerte à l'opérateur.
- La panne du fournisseur d'e-mails ne bloque pas les SMS.
- Webhooks signés pour le paiement et le statut de livraison.
- Connexion d'administration limitée en débit ; données d'envoi purgées après 12 mois.
- Tests automatisés sur la détection, les envois, le paiement, l'authentification d'administration et la limitation de débit.

## À 100 fois le volume, j'étudierais

- Les limites de débit des fournisseurs et le coût par alerte, avec un second fournisseur.
- La diffusion parallèle par partition plutôt que page après page.
- Les métriques et le traçage entre détection, file et livraison.
- Des tests de charge rejouant une alerte complète sans contacter personne.
