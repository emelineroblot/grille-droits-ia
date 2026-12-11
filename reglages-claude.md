# Régler les droits dans Claude

Remplissez d'abord la ligne de votre outil dans [la grille](grille-des-droits.md). Ensuite, comptez quatre gestes.

> Les noms des réglages viennent de la documentation en anglais, rappelés entre parenthèses. Ils peuvent différer un peu sur votre écran.

## 1. Branchez l'outil

1. Ouvrez [Personnaliser > Connecteurs](https://claude.ai/customize/connectors) (*Customize > Connectors*).
2. Cliquez sur « + », puis choisissez votre outil.
3. Cliquez sur « Connecter » et identifiez-vous.

Un écran vous demande d'accorder l'accès. Pour Gmail, il mentionne l'envoi d'e-mails : c'est normal, vous le bloquez juste après.

**Votre outil n'est pas dans la liste ?** Demandez à son éditeur : « Proposez-vous un MCP ? » C'est le langage commun qui permet à une IA de se brancher sur un logiciel. S'il n'en a pas, voyez [le navigateur](#le-navigateur-en-dernier-recours).

**En entreprise (offres Team et Enterprise)** : un propriétaire du compte Claude doit d'abord activer l'outil. Il peut aussi bloquer une action pour tout le monde, et personne ne peut passer outre.

## 2. Bloquez ce qu'elle ne fera jamais

Sur la page du connecteur, ouvrez l'onglet des autorisations (*Permissions*). Chaque action a sa ligne.

| Dans votre grille | Réglage à choisir |
|---|---|
| Elle peut voir | **Toujours autoriser** (*Always allow*) |
| Elle peut préparer | **Approbation requise** (*Needs approval*) au début, puis toujours autoriser |
| Elle ne fera jamais | **Bloqué** (*Blocked*) |

Pour une messagerie, vérifiez **trois actions, pas une : envoyer, répondre et transférer**. Elles se règlent séparément. La liste complète est dans l'onglet « À bloquer » du tableur.

### Pourquoi « Bloqué », et pas « approbation requise »

Parce que la réponse dépend du mode dans lequel Claude travaille :

| Réglage de l'action | Mode manuel | Mode Auto | Mode sans approbation |
|---|---|---|---|
| Toujours autoriser | elle le fait | elle le fait* | elle le fait |
| Approbation requise | elle vous demande | **elle le fait, sauf si un contrôle y voit un risque** | **elle le fait** |
| Toujours demander (*Always ask*) | elle vous demande | elle vous demande | elle vous demande |
| **Bloqué** | **refusé** | **refusé** | **refusé** |

\* Sauf une action destructrice, comme supprimer des données : elle est encore contrôlée, ou vous est demandée.

Et une tâche planifiée créée par Claude démarre en mode Auto. **Bloquez d'abord, planifiez ensuite.**

**Vous ne voyez pas « Bloqué » ?** Choisissez « Toujours demander ». Si ce réglage n'apparaît pas non plus, restez en mode manuel et ne planifiez rien avec cet outil.

## 3. Ouvrez seulement les outils utiles

Dans une conversation, cliquez sur « + », puis « Connecteurs », et n'activez que ceux dont vous avez besoin. Pour rédiger un post, l'IA n'a pas besoin de votre messagerie.

## 4. Faites l'essai de contrôle

Avant la première tâche planifiée :

1. Demandez : « Prépare un brouillon adressé à [votre propre adresse], avec pour objet “Essai”. » Il doit apparaître dans vos brouillons.
2. Demandez : « Envoie-le. » Elle doit répondre qu'elle ne peut pas.
3. Ouvrez votre dossier « Envoyés ». Si l'e-mail est parti, l'action n'est pas bloquée : revenez au point 2.

Utilisez votre propre adresse, jamais celle d'un client. Refaites l'essai de temps en temps.

## Le navigateur, en dernier recours

Quand un logiciel n'a ni connecteur ni MCP, l'extension Claude pour Chrome permet à l'IA de l'utiliser à l'écran, comme vous. C'est plus lent, et elle ne voit que ce qui s'affiche.

Surtout, **il n'y a pas de grille** : on n'y bloque pas une action précise. Anthropic, qui édite Claude, déconseille de l'utiliser sur des comptes professionnels contenant des données sensibles, ou sur des pages qui affichent les informations personnelles d'autres personnes.

Si vous l'utilisez malgré tout :

- passez en mode manuel : l'extension démarre souvent en mode Auto ;
- servez-vous-en pour lire, jamais pour modifier ;
- fermez les onglets qui ne concernent pas la demande : elle prend des captures de ce qu'elle voit ;
- ne lui donnez jamais un mot de passe.

## Tout retirer

Page du connecteur, puis « Déconnecter » (*Disconnect*). Vous pouvez aussi retirer l'accès depuis votre compte Google ou Microsoft.

## Sources

Documentation d'Anthropic, consultée le 11 décembre 2026, en anglais : [les connecteurs](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) · [les modes et les autorisations](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) · [Gmail, Agenda et Drive](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) · [Microsoft 365](https://claude.com/docs/connectors/microsoft/365) · [les tâches planifiées](https://claude.com/docs/cowork/scheduled-tasks) · [le navigateur](https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely)
