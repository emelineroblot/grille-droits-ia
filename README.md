# La grille des droits : branchez l'IA sur vos outils, sans perdre le contrôle

### → [Télécharger la grille (tableur)](https://github.com/emelineroblot/grille-droits-ia/raw/main/grille-des-droits.xlsx)

Elle s'ouvre dans Excel, Google Sheets ou LibreOffice. Vous pouvez aussi [la lire en ligne](grille-des-droits.md).

**Le principe tient en une phrase : elle lit, elle prépare, vous envoyez.**

Pour chacun de vos outils, la grille vous fait écrire trois choses : ce que l'IA peut voir, ce qu'elle peut préparer, et ce qu'elle ne fera jamais. Puis vous reportez ces droits dans Claude.

C'est la ressource d'une vidéo de la chaîne [EMDIGITAL](https://www.youtube.com/@emdigitalfr). Aucune ligne de code.

| Fichier | Contenu |
|---|---|
| [`grille-des-droits.xlsx`](https://github.com/emelineroblot/grille-droits-ia/raw/main/grille-des-droits.xlsx) | La grille à remplir, 7 outils déjà remplis en exemple, les actions à bloquer |
| [`grille-des-droits.md`](grille-des-droits.md) | Les mêmes exemples, à lire en ligne |
| [`reglages-claude.md`](reglages-claude.md) | Où régler les droits dans Claude, et l'essai qui vérifie que rien ne part |
| [`consignes.md`](consignes.md) | Les demandes à copier : les premières questions, la relance, les deux tâches planifiées |

## Le point à ne pas manquer

**« Demander mon accord » n'est pas « interdire ».**

Dans Claude, chaque action d'un outil a son propre réglage. Si l'envoi d'un e-mail est réglé sur « approbation requise », il peut quand même partir sans vous être soumis : en mode automatique, c'est un contrôle de Claude qui décide, pas vous.

**Pour les actions que l'IA ne doit jamais faire, choisissez « Bloqué ».** C'est le seul réglage qui tient dans tous les modes. Le détail est dans [`reglages-claude.md`](reglages-claude.md).

## Les 4 étapes

1. **Faites la liste des droits.** Sur papier ou dans le tableur, avant le premier clic. Un outil à la fois : commencez par votre messagerie.
2. **Connectez avec le minimum.** Branchez l'outil, bloquez ce que l'IA ne doit jamais faire, puis faites [l'essai de contrôle](reglages-claude.md#4-faites-lessai-de-contrôle).
3. **Commencez en lecture.** Vos [premières demandes](consignes.md#1-les-premières-demandes) ne modifient rien : vous voyez ce que l'IA comprend, et ce qu'elle rate.
4. **Automatisez la lecture.** Quand les réponses vous conviennent, faites-en des [tâches planifiées](consignes.md#3-les-tâches-planifiées). Le reste, vous l'ouvrez quand vous êtes prêt.

## Ce qu'il vous faut

- **Un compte Claude.** Un abonnement payant est nécessaire pour les tâches planifiées.
- **Vos comptes habituels** : messagerie, agenda, fichier clients.
- **Pour une messagerie Microsoft d'entreprise** : l'accord de votre administrateur. C'est lui aussi qui autorise, ou non, la création de brouillons.

## Vos données

- L'IA ne voit que ce que votre compte permet de voir, dans les outils que vous branchez.
- Ce qu'elle lit est conservé avec la conversation. Supprimer la conversation supprime ces données.
- Anthropic, l'éditeur de Claude, indique ne pas entraîner ses modèles sur les données des connecteurs Gmail, Agenda et Drive. En revanche, sur un compte individuel, les passages repris dans vos conversations peuvent servir si vous avez accepté l'entraînement : vérifiez ce réglage dans votre compte.
- Vos e-mails contiennent des données de vos clients : inscrivez cet usage dans votre registre de traitements.

> Je ne suis pas avocate. Faites valider votre dispositif par un juriste ou votre DPO si vous avez un doute.

## Limites

- **Les connecteurs évoluent.** Les réglages décrits ici ont été relevés dans la documentation de Claude le 11 décembre 2026. Une nouvelle action peut apparaître : relisez vos droits de temps en temps.
- **Un e-mail reçu peut contenir une consigne piégée**, écrite pour tromper l'IA. C'est une raison de plus de bloquer les envois.
- **L'IA peut se tromper** sur une date ou un dossier. Relisez chaque brouillon avant de l'envoyer.
- **Le navigateur est un dernier recours.** On n'y règle pas les droits action par action.

## Aller plus loin

Vous voulez qu'on regarde ensemble quels outils brancher dans votre entreprise, et avec quels droits ? Je propose un **diagnostic gratuit de 30 minutes** : [prendre rendez-vous](https://tidycal.com/emelineroblot/30-minute-meeting?utm_source=github&utm_medium=readme&utm_campaign=ia-connecter-outils).

## Licence

[MIT](LICENSE) : vous pouvez utiliser, modifier et redistribuer cette grille, y compris pour vos clients.
