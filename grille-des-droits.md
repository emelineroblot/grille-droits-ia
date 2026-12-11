# La grille des droits

Pour la remplir : [télécharger le tableur](https://github.com/emelineroblot/grille-droits-ia/raw/main/grille-des-droits.xlsx).

**Elle lit, elle prépare, vous envoyez.** Si vous hésitez entre deux colonnes, mettez l'action dans « Elle ne fera jamais ». Vous pourrez toujours ouvrir plus tard.

## Un modèle vide

| Outil | Elle peut voir | Elle peut préparer | Elle ne fera jamais |
|---|---|---|---|
| Ma messagerie |  |  |  |

## 7 exemples à adapter

| Outil | Elle peut voir | Elle peut préparer | Elle ne fera jamais | À savoir |
|---|---|---|---|---|
| **Gmail** | Les e-mails, les fils, les brouillons | Un brouillon dans votre messagerie | Envoyer, répondre, transférer, mettre à la corbeille, marquer comme indésirable, créer un filtre | Envoyer, répondre et transférer sont trois actions différentes : bloquez les trois. |
| **Outlook (Microsoft 365)** | Les e-mails | Un brouillon dans votre messagerie | Envoyer, modifier les filtres, activer une réponse automatique | Compte d'entreprise : votre administrateur doit donner son accord, et c'est lui qui autorise les brouillons. |
| **Agenda** | Les événements, vos disponibilités | Une proposition de créneau, dans la conversation | Créer, modifier ou supprimer un événement, répondre à une invitation | Créer un événement peut envoyer une invitation à vos clients. |
| **Fichier clients (CRM)** | Les fiches, les échanges, l'avancement des dossiers | La liste des clients à relancer, dans la conversation | Créer, modifier ou supprimer une fiche, publier, envoyer une campagne | Les actions varient d'un logiciel à l'autre : relisez-les toutes au branchement. |
| **Documents (Google Drive, Notion)** | Les documents utiles | Un nouveau document | Modifier un document existant, le partager, le supprimer | L'IA voit tout ce que votre compte permet de voir. |
| **Messagerie d'équipe (Slack, Teams)** | Les canaux utiles | Un message, dans la conversation | Envoyer un message | Un message d'équipe part à votre nom, comme un e-mail. |
| **Logiciel sans connecteur (navigateur)** | Ce qui s'affiche à l'écran | Une liste, un tri | Modifier, valider, saisir un mot de passe | Dernier recours : ici, aucune action ne peut être bloquée. Restez en mode manuel, sans données sensibles. |

## Les actions à bloquer

À régler sur « Bloqué » dans Claude ([comment faire](reglages-claude.md)). Liste relevée le 11 décembre 2026, à compléter avec ce que vous voyez sur votre écran.

| Outil | Action | Son nom technique |
|---|---|---|
| Gmail | Envoyer un e-mail | `send_message` |
| Gmail | Répondre | `reply` |
| Gmail | Transférer | `forward` |
| Gmail | Mettre à la corbeille | `trash_message`, `trash_thread` |
| Gmail | Marquer comme indésirable | `mark_message_spam`, `mark_thread_spam` |
| Gmail | Créer un filtre | `create_filter` |
| Google Agenda | Créer un événement | `create_event` |
| Google Agenda | Modifier un événement | `update_event` |
| Google Agenda | Supprimer un événement | `delete_event` |
| Google Agenda | Répondre à une invitation | `respond_to_event` |
| HubSpot | Créer, modifier, publier | toutes celles qui commencent par manage_ |
| Notion | Modifier une page ou une base | `notion-update-page`, `notion-update-data-source` |
| Slack | Envoyer un message | `slack_send_message` |
| Autre outil | Envoyer, modifier, supprimer, partager | send, reply, forward, update, delete, share… |
