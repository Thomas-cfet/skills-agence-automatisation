---
name: "audit-pme-automatisation"
description: "Audite une PME à partir de son site ou de sa description et propose les 3 automatisations du catalogue de l'agence qui lui feraient gagner le plus de temps."
---

# Audit d'automatisation pour une PME

But : en quelques minutes, savoir quoi proposer à une PME et pourquoi. Le résultat sert à personnaliser un email de prospection ou à préparer un premier appel.

## Entrées
- Le nom de l'entreprise et/ou l'URL de son site (obligatoire).
- Le catalogue de l'agence, s'il est fourni dans le projet ou la conversation. Sinon, raisonne avec les catégories ci-dessous et signale que le catalogue manque.

## Étapes
1. **Comprendre l'entreprise.** Lis le site (accueil, services, à propos, contact, recrutement). Note : secteur, taille estimée, clients (B2B ou B2C), canaux de vente, outils visibles (prise de rendez-vous, boutique en ligne, formulaire, chat, CRM, newsletter).
2. **Repérer les tâches répétitives probables**, par service :
   - Ventes et CRM : relances, qualification des leads, devis.
   - Comptabilité : facturation, relances d'impayés, rapprochement.
   - Service client : réponses aux questions fréquentes, tickets, avis clients.
   - Logistique : suivi de commandes et de livraisons, stocks.
   - RH : recrutement, onboarding, plannings.
   - Marketing : réseaux sociaux, emailing, reporting.
   - Reporting : tableaux de bord, consolidation de fichiers Excel.
3. **Choisir les 3 automatisations** au meilleur rapport gain / difficulté. Pour chacune, donne : le problème probable, l'automatisation proposée (nom du catalogue si disponible), le gain estimé (en heures par mois, en fourchette prudente), la difficulté (1 à 3), et si elle demande l'accès à des données personnelles ou à des API du client.
4. **Choisir l'essai gratuit** : la plus simple et la plus visible des 3.
5. **Écrire une accroche** de 2 phrases pour un email, qui cite un élément précis du site.

## Format de sortie
- Une ligne de contexte sur l'entreprise.
- Un tableau : Automatisation | Problème résolu | Gain estimé | Difficulté | Accès données client.
- L'essai gratuit recommandé, en une phrase.
- L'accroche email.
- Les hypothèses : ce qui est déduit et non vérifié.

## Règles
- Distingue toujours ce que tu as lu sur le site de ce que tu supposes.
- N'invente aucun chiffre sur l'entreprise (CA, nombre de salariés) : écris « non trouvé ».
- Les gains sont des estimations : donne des fourchettes et dis-le.
- Si une automatisation touche à des données personnelles, précise qu'elle demandera l'accord écrit du client.