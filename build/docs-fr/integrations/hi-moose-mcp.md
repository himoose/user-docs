---
source_hash: 1c3ea01cdb1839a62f54440d1a1a57cc7a9c3b8dee74b90677174841371680a4
---
!!! note "Traduction automatique"
    Cette page a été traduite par IA. La version anglaise fait foi.

    [La lire en anglais](https://himoose.com/docs/integrations/hi-moose-mcp/)

# Hi, Moose MCP

## À quoi ça sert

Présentation, liste des outils et questions-réponses : [himoose.com/hi-moose-mcp](https://himoose.com/fr/hi-moose-mcp/). Cette page est le guide de configuration. La [référence des outils](hi-moose-mcp/tools.md) décrit chaque outil avec ce qu'il prend et ce qu'il renvoie, et le [dépannage](hi-moose-mcp/troubleshooting.md) couvre l'appareil hôte, les tâches en attente et les problèmes de connexion. [Sécurité et traitement des données](hi-moose-mcp/security.md) répond aux questions qu'une revue de sécurité pose avant qu'une équipe ne se connecte.

Hi, Moose MCP permet aux applications d'IA dans lesquelles vous travaillez déjà d'utiliser Hi, Moose. Ajoutez-le comme connecteur MCP dans Claude, ChatGPT ou toute autre application compatible MCP avec connexion, connectez-vous avec votre compte Hi, Moose et demandez du travail à Hi, Moose depuis cette application. MCP (Model Context Protocol) est le standard que ces applications utilisent pour se connecter à des outils externes.

Le travail s'exécute sur l'un de vos propres appareils, l'**appareil hôte**, où Hi, Moose reste ouvert et connecté. Les résultats reviennent dans l'application et sont enregistrés dans votre [Library](../library/overview.md).

## Ce qu'une application connectée peut faire

Avec les outils actuels, une application connectée peut :

- Lister vos projets Hi, Moose
- Lister les briefs et brouillons enregistrés dans votre Library
- Vérifier si votre site couvre déjà un sujet, avec les pages qui le couvrent et la date de l'exploration vérifiée
- Créer un brief de contenu
- Rédiger un brouillon à partir d'un brief
- Actualiser un contenu que vous avez déjà : comparer une page en ligne, un brouillon enregistré ou un texte collé avec les résultats de recherche actuels, et obtenir un brief d'actualisation avec les manques et un brouillon révisé
- Créer une image à la une, avec le texte alternatif pour la page
- Rédiger une FAQ avec le balisage FAQPage pour un brouillon enregistré ou une page de votre site
- Rédiger les points clés d'un brouillon enregistré ou d'une page de votre site
- Relire un brouillon écrit n'importe où avant sa publication : jusqu'à cinq constats vérifiés, chacun avec le passage exact et la correction, dans une forme fixe qu'une personne peut lire ou qu'un agent peut appliquer
- Vérifier le côté technique d'une page, en ligne ou sur un site de prévisualisation avant le lancement : si les robots des moteurs de recherche et des IA peuvent la récupérer, si elle peut être indexée et ce qui ne va pas dans son HTML, avec, sur demande, une comparaison avec la page qu'elle remplace
- Lancer un audit AEO d'une page en ligne, d'un brouillon enregistré ou d'un texte collé, avec scores, problèmes et corrections proposées
- Planifier les liens internes d'une page, d'un brouillon enregistré ou d'un texte collé : vers quelles pages explorées elle devrait pointer, avec le texte d'ancrage, et quelles pages devraient pointer vers elle
- Répondre à « apparaissons-nous dans la recherche IA pour ce sujet ? » à partir des résultats de visibilité enregistrés : par moteur, si votre marque a été mentionnée ou citée lors de la dernière exécution et avant, avec un court extrait de la dernière réponse
- Lire le texte complet d'une réponse de recherche IA enregistrée
- Lister les opportunités qui méritent du travail, les mêmes lignes classées que l'onglet Opportunités : l'écart exact, la prochaine étape, la priorité et les preuves, avec le détail complet d'une ligne sur demande
- Lire les données de performance dans la recherche Google de la propriété Search Console connectée au projet : clics, impressions, taux de clics et position moyenne, par requête, page, date, pays ou appareil, avec une comparaison à une période antérieure sur demande
- Transformer une page en ligne, un brouillon enregistré ou un texte collé en épisode audio « écouter cet article », avec l'extrait du lecteur intégrable pour la page ; les voix, la durée, la langue et l'apparence du lecteur se choisissent sur la [page des réglages audio](https://himoose.com/fr/hi-moose-mcp/audio/) et se collent dans le chat sous la forme d'une seule ligne de réglages
- Restyler le lecteur d'un épisode audio existant sans régénérer l'audio
- Récupérer un travail terminé

Elle ne peut pas modifier les réglages ni les membres de l'équipe, et ne peut rien supprimer. D'autres outils arrivent.

## Avant de commencer

1. Ouvrez Hi, Moose sur l'appareil qui doit exécuter le travail et connectez-vous.
2. Allez dans **Paramètres → Hi, Moose MCP** et choisissez cet appareil comme appareil hôte du projet. Seul le propriétaire du compte peut choisir l'appareil hôte.
3. Copiez l'adresse du serveur affichée à cet endroit :

```text
https://mcp.himoose.com/mcp
```

### Modèle pour les tâches de rédaction

Dans **Paramètres → Hi, Moose MCP**, le propriétaire du compte choisit aussi le **modèle pour les tâches de rédaction** : le modèle qui rédige les briefs, brouillons, FAQ, points clés, actualisations de contenu et audits AEO demandés par une application MCP. Les images à la une utilisent le modèle d'images. Par défaut, c'est Claude Sonnet 5.5. La liste correspond au sélecteur de modèles du chat, les modèles hors de votre forfait étant grisés ; si un modèle enregistré quitte votre forfait plus tard, les tâches de rédaction reviennent au modèle par défaut jusqu'à ce que vous en choisissiez un autre. Les membres de l'équipe voient quel modèle est utilisé mais ne peuvent pas le changer. Une vérification technique de page n'utilise ce modèle que pour une seule partie : la comparaison avec ce que l'ancienne page obtient dans la recherche Google et les réponses d'IA.

## Connecter dans Claude

Cette section concerne Claude.ai dans le navigateur et l'application de bureau Claude. Claude Code, l'outil en terminal, a sa propre section plus bas.

1. Ouvrez **Paramètres → Connecteurs** (aussi accessible à claude.ai/customize/connectors).
2. Choisissez **Ajouter un connecteur personnalisé**. Saisissez un nom qui apparaîtra dans votre liste de connecteurs, par exemple `Hi, Moose`, collez l'adresse du serveur et cliquez sur **Continuer**.

    ```text
    https://mcp.himoose.com/mcp
    ```

    ![Fenêtre « Ajouter un connecteur personnalisé » de Claude avec le nom Hi, Moose et l'adresse du serveur renseignés](../assets/images/connect-hi-moose-mcp-to-claude.webp)

3. Sur l'écran suivant, gardez les réglages détectés par Claude : **Se connecter maintenant** sous Authentification et **Utiliser l'identité publiée de Claude** sous Client OAuth. N'ajoutez aucun en-tête de requête. Dans Avancé, laissez le transport en automatique ; le serveur utilise Streamable HTTP. Cliquez sur **Ajouter**.

4. Cliquez sur **Connecter** à côté de Hi, Moose MCP. Une page Hi, Moose s'ouvre, montre ce que l'application pourra faire et vous demande de vous connecter avec votre compte Hi, Moose.
5. Démarrez une nouvelle conversation et demandez par exemple : « Liste mes projets Hi, Moose ».

Sur les offres Team et Enterprise, un propriétaire ajoute d'abord le connecteur pour l'organisation, puis chaque membre se connecte.

## Connecter dans Claude Code

Claude Code est l'outil en ligne de commande d'Anthropic pour les développeurs. Si vous travaillez plutôt dans Claude.ai ou l'application de bureau Claude, utilisez la section ci-dessus. Exécutez ceci dans un terminal :

```text
claude mcp add --transport http himoose https://mcp.himoose.com/mcp
```

Lancez ensuite `/mcp` dans Claude Code et suivez la connexion.

## Connecter dans ChatGPT

ChatGPT prend en charge les serveurs MCP personnalisés dans ses offres payantes. Les noms des menus changent de temps en temps ; voici le chemin actuel.

1. Ouvrez **Paramètres → Apps** (appelé **Connecteurs** dans certaines versions). Dans les espaces Business et Enterprise, un propriétaire doit parfois d'abord autoriser les connecteurs personnalisés.
2. Choisissez **Ajouter**, puis **Créer un serveur MCP personnalisé**. Les anciennes versions affichent **Créer une app MCP** et peuvent exiger d'abord le **Mode développeur** dans les réglages avancés.
3. Collez l'adresse du serveur, choisissez **OAuth** comme authentification et enregistrez.

    ```text
    https://mcp.himoose.com/mcp
    ```

4. Connectez-vous avec votre compte Hi, Moose sur la page qui s'ouvre.
5. Dans une conversation, activez le connecteur pour cette conversation et demandez du travail à Hi, Moose.

## Autres applications

Toute application capable d'ajouter un serveur MCP distant avec connexion OAuth fonctionne de la même façon : ajoutez l'adresse du serveur, connectez-vous avec votre compte Hi, Moose et utilisez-le depuis là.

```text
https://mcp.himoose.com/mcp
```

## Skills pour Claude et ChatGPT

Hi, Moose publie sur GitHub des skills gratuits et open source pour l'optimisation pour les moteurs de réponse (AEO), aussi appelée GEO ou AI SEO : [himoose/aeo-skills](https://github.com/himoose/aeo-skills) (licence MIT). Un skill est un dossier d'instructions que votre application d'IA suit pour un type de tâche précis ; ceux-ci utilisent le format ouvert [Agent Skills](https://agentskills.io).

Il y a trois skills, et tous fonctionnent via Hi, Moose MCP :

- `ai-visibility` lit les résultats de recherche IA que Hi, Moose a déjà enregistrés. Il ne lance jamais de nouvelle vérification, ne modifie aucun réglage et ne publie rien. Demandez par exemple :
    - « Crée mon tableau de bord de visibilité dans la recherche IA. » C'est le résultat par défaut : un tableau de bord interactif sur une seule page HTML. Choisissez 7, 30 ou 90 jours ou vos propres dates, filtrez par moteur d'IA, survolez un graphique pour voir les chiffres, comparez votre marque suivie aux concurrents, voyez les réponses qui ont laissé votre marque de côté et avancez dans une liste de tâches avec des boutons **Open in Hi, Moose**. Les graphiques s'enregistrent en PNG, les chiffres en CSV et la page en PDF.
    - « Rédige mon rapport de visibilité dans la recherche IA sous forme de texte pour un e-mail. » Vous obtenez un court rapport écrit.
    - « Sur quoi devrais-je travailler cette semaine pour apparaître davantage dans la recherche IA ? » Vous obtenez vos corrections en attente sous forme de liste de tâches classée par priorité.
- `weekly-content-plan` lit votre liste d'Opportunités, garde le travail de rédaction, le regroupe par thème, vérifie votre site et vos briefs enregistrés pour que rien ne soit écrit deux fois, et choisit les trois contenus principaux de la semaine avec les preuves derrière chacun. Sur demande, il prépare un brief documenté pour chacun. Demandez « Que devrais-je écrire cette semaine ? ».
- `publish-ready-draft` mène une opportunité ou un sujet jusqu'à un article terminé : le brief, le brouillon dans la voix de votre marque, l'audit AEO avec ses corrections de texte appliquées, les liens internes issus de l'exploration de votre site, les points clés et la FAQ avec balisage schema, et l'image à la une. Demandez « Rédige l'article de l'opportunité 3 et prépare-le pour la publication ». Pour une page qui existe déjà, il actualise la page au lieu d'en écrire une nouvelle.

Les skills fonctionnent avec toutes les offres. Les scores de sentiment, de narration et d'exactitude des fonctionnalités font partie des offres payantes ; les mentions, les citations, le rang et les concurrents fonctionnent avec toutes les offres. Les briefs s'appuient sur une recherche en direct, que les offres gratuites obtiennent une fois par jour. Comme pour chaque outil Hi, Moose MCP, gardez Hi, Moose ouvert sur l'appareil hôte pendant que vous posez vos questions.

### Ajouter le skill dans Claude.ai ou l'application de bureau Claude

1. Sur la [page GitHub](https://github.com/himoose/aeo-skills), cliquez sur **Code → Download ZIP** et décompressez le fichier.
2. Ouvrez le dossier `skills` et compressez seul en ZIP le dossier du skill voulu, par exemple `ai-visibility`, pour obtenir `ai-visibility.zip` avec le dossier `ai-visibility` à l'intérieur. Répétez l'opération pour chaque skill voulu.
3. Dans Claude, allez dans **Customize → Skills**, cliquez sur **+**, puis sur **Create skill → Upload a skill**, et choisissez le ZIP.
4. Vérifiez que **code execution** est activé dans les réglages de Claude ; les skills en ont besoin.
5. Ouvrez une nouvelle conversation, vérifiez que le connecteur Hi, Moose y est activé, et posez votre question.

### Ajouter le skill dans Claude Code

Le dépôt est aussi un plugin Claude Code. Une seule installation ajoute les trois skills et le connecteur Hi, Moose :

```text
/plugin marketplace add himoose/aeo-skills
/plugin install himoose@himoose
```

Lancez ensuite `/mcp`, choisissez `plugin:himoose:himoose` puis **Authenticate** pour vous connecter. Si vous avez déjà ajouté Hi, Moose avec `claude mcp add` comme indiqué plus haut, les mêmes outils apparaissent deux fois ; supprimez l'un des deux dans `/mcp`. Demandez en langage naturel, ou lancez `/himoose:ai-visibility`, `/himoose:weekly-content-plan` ou `/himoose:publish-ready-draft`.

### Ajouter le skill dans ChatGPT

Les skills ne sont disponibles que sur certaines offres ChatGPT ; OpenAI cite les espaces Business, Enterprise, Healthcare et Edu ([Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)).

1. Connectez Hi, Moose MCP dans ChatGPT comme décrit plus haut.
2. Ajoutez comme skill chaque dossier de skill voulu du dépôt GitHub, par exemple `skills/ai-visibility`, en suivant les instructions d'OpenAI pour votre espace de travail.
3. Dans une conversation, tapez `@` pour choisir le skill, ou posez simplement votre question.

## Comment une demande s'exécute

1. L'application envoie votre demande à Hi, Moose MCP.
2. Hi, Moose MCP la transmet à l'appareil hôte, qui exécute le travail avec l'exploration, le Brand Truth et la recherche du projet.
3. Le résultat revient dans l'application et est enregistré dans votre Library.

Un brief, un brouillon, une image, une FAQ ou une liste de points clés prend une à trois minutes, une relecture de brouillon une à deux, une vérification technique de page une à trois, un audit AEO deux à quatre, et une actualisation de contenu trois à six. Une question de visibilité obtient sa réponse en quelques secondes, et la liste des opportunités en moins d'une minute. Si l'application dit que le travail est toujours en cours, demandez-lui de vérifier à nouveau ; elle récupère le résultat dès qu'il est prêt.

Sur les forfaits gérés, les briefs, les brouillons, les FAQ, les points clés, les images à la une, les audits AEO et les relectures de brouillon s'exécutent dans le cloud de Hi, Moose quand le projet n'a pas d'appareil hôte ou que l'hôte n'est pas en ligne. Une exécution dans le cloud utilise le Brand Truth et la voix de marque enregistrés pour le projet. Elle ne peut pas lire l'exploration du site ni les règles de marque, qui restent sur l'appareil hôte. Pour tous les autres outils, et sur les forfaits BYOK, l'application reçoit un message indiquant que l'appareil hôte est éteint ou déconnecté. Une vérification technique de page est la seule exception : elle s'exécute dans le cloud sur tous les forfaits, forfaits BYOK compris, avec une limite sur les exécutions dans le cloud pour chaque compte.

Les tâches qui s'exécutent sur l'appareil hôte s'exécutent avec le compte qui y est connecté : la Library qu'elles lisent et écrivent est donc celle de ce compte. Le tableau **Tâches récentes des agents** dans les Paramètres montre ce qui a été demandé, par quelle application, et si c'est terminé.

## Déconnecter une application

Allez dans **Paramètres → Hi, Moose MCP**. Le tableau **Applications connectées** liste chaque application connectée à votre compte. **Révoquer** déconnecte cette application. Cela peut prendre jusqu'à une minute, et l'application pourra se reconnecter plus tard. L'accès expire aussi de lui-même après 30 jours sans utilisation.
