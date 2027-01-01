# Trois skills Claude pour une agence d'automatisation

De la découverte d'une PME à la livraison, trois procédures réutilisables.

| Skill | Entrée | Sortie |
|---|---|---|
| [`audit-pme-automatisation`](audit-pme-automatisation/SKILL.md) | Le site d'une PME | Les 3 automatisations qui lui feraient gagner le plus de temps, et une accroche d'email |
| [`proposition-commerciale-automatisation`](proposition-commerciale-automatisation/SKILL.md) | Un besoin ou un audit | Une proposition chiffrée d'une page |
| [`mode-emploi-client`](mode-emploi-client/SKILL.md) | Une automatisation choisie | Un guide qu'une personne non technique suit seule |

```mermaid
flowchart LR
  A[Site de la PME] --> B[audit-pme] --> C[proposition-commerciale] --> D{Format choisi}
  D -->|Le client installe| E[mode-emploi-client]
  D -->|Nous installons| F[Accord écrit puis intervention]
```

## Installer

- **Claude Code** : copier les dossiers voulus dans `.claude/skills/` du projet, ou `~/.claude/skills/` pour tous les projets.
- **Claude** : compresser un dossier en `.zip` et l'ajouter depuis les réglages des skills.

## Garde-fous communs

- Séparer ce qui a été lu de ce qui est supposé, et écrire « non trouvé » plutôt qu'inventer.
- Annoncer les gains comme des estimations, en fourchette.
- Ne jamais écrire un mot de passe ou une clé dans un document.
- Rappeler l'accord écrit du client dès que des données personnelles sont touchées.

Voir aussi le [catalogue](https://github.com/Thomas-cfet/catalogue-automatisations-pme) et les [modèles de contrats](https://github.com/Thomas-cfet/modeles-contrats-automatisation).

---

Projet de Thomas Coiffet, réalisé avec Claude.
