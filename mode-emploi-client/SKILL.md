---
name: "mode-emploi-client"
description: "Rédige le mode d'emploi détaillé d'une automatisation pour un client non technicien : prérequis, étapes numérotées, vérifications et dépannage."
---

# Mode d'emploi client

But : qu'une personne non technique installe l'automatisation seule, sans nous appeler.

## Entrées
- L'automatisation : ce qu'elle fait, les outils utilisés (Google Sheets, Gmail, Zapier, Make, n8n, Apps Script, etc.).
- Le pipeline source, s'il existe (lien GitHub, fichier, script).
- Le niveau du client, s'il est connu.

## Structure
1. **En une phrase** : ce que fait l'automatisation, et ce qu'elle fera gagner.
2. **Avant de commencer** : la liste des prérequis (comptes, accès, abonnements, droits administrateur), et le temps total estimé.
3. **Étapes** : numérotées, une action par étape. Pour chacune : où cliquer ou quoi coller, ce qu'on doit voir ensuite, et une capture à prévoir (indiquée par « [Capture : ...] »).
4. **Vérifier que ça marche** : un test simple, avec le résultat attendu.
5. **Si ça ne marche pas** : les 3 à 5 erreurs les plus probables et leur solution.
6. **Sécurité** : où sont stockés les accès, qui peut les voir, comment couper l'automatisation.
7. **Besoin d'aide ?** : proposer l'option intervention, sans insister.

## Règles
- Phrases courtes, vocabulaire courant ; explique chaque terme technique la première fois.
- Ne demande jamais au client d'écrire un mot de passe ou une clé API dans le document : indique où la saisir lui-même.
- Si l'automatisation vient d'un pipeline open source, vérifie et mentionne sa licence.
- Si tu n'es pas sûr d'un nom de menu ou de bouton dans un outil, vérifie dans sa documentation officielle avant de l'écrire.