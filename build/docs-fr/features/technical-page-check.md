---
source_hash: 96117e0395627eabc92e44f26d438f8509ad45b627c30f026ca54fb986808a34
---
!!! note "Traduction automatique"
    Cette page a été traduite par IA. La version anglaise fait foi.

    [La lire en anglais](https://himoose.com/docs/features/technical-page-check/)

# Vérification technique de page

## À quoi cela sert

Une vérification technique de page examine le côté technique d'une page : si les robots des moteurs de recherche et des IA peuvent la récupérer, si elle peut être indexée, et ce qui ne va pas dans son HTML. Elle fonctionne sur une page en ligne et sur une page de prévisualisation ou de préproduction avant le lancement : vous pouvez donc trouver les problèmes d'une page refaite avant qu'elle ne remplace la page en ligne.

Les vérifications de la page sont des règles fixes, sans aucun modèle : la même page donne donc le même résultat. Une page sans problème donne une liste vide, et c'est un résultat normal. La vérification est disponible sur toutes les offres, y compris l'offre gratuite.

Elle ne juge pas la rédaction et ne note pas la page. Utilisez une [AEO audit](aeo-audits.md) pour l'audit de contenu noté.

## Lancer une vérification

1. Ouvrez le menu **Outils** et choisissez **Vérification technique de page**, ou demandez-la dans le chat, par exemple « Vérifie les problèmes techniques de cette page ».
2. Saisissez l'**Adresse de la page**. Une vérification couvre une page. Une adresse de prévisualisation ou de préproduction convient quand elle ne demande pas de mot de passe.
3. Si cette page en remplace une existante, saisissez aussi l'**Adresse de l'ancienne page**. Ce champ est facultatif.
4. Cliquez sur **Vérifier cette page**. Une vérification prend une à trois minutes.

Choisissez un projet avant de commencer. La page n'a pas besoin d'appartenir au site du projet.

## Ce que montre le résultat

Le résultat commence par deux réponses :

- **Les robots d'exploration peuvent-ils récupérer cette page ?** Oui, en partie ou non. La section **Robots d'exploration** liste Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot et Perplexity-User. Chaque ligne vient des règles `robots.txt` pour ce robot et d'une requête qui porte son nom.
- **Cette page peut-elle être indexée ?** Oui ou non, avec la raison exacte : le code de statut, une balise ou un en-tête `noindex`, `robots.txt`, ou une URL canonique qui pointe vers une autre page.

Les constats suivent, répartis entre **Problèmes** et **Mineurs**. Chaque constat nomme ce qui ne va pas et a trois lignes : **Où** (l'élément, l'URL ou la valeur exacts), **Pourquoi c'est important** et **Étape suivante** (l'étape à suivre).

La vérification couvre :

- les redirections et le temps de réponse
- l'URL canonique et le sitemap
- ce qui n'existe qu'après l'exécution de JavaScript (texte, titres de section, liens, titre, URL canonique, données structurées), en comparant le HTML envoyé par le serveur avec la page chargée dans un navigateur
- le titre, la méta-description, les balises de partage, la balise de langue et la balise viewport
- le nombre de H1, l'ordre des titres de section, les données structurées qui ne peuvent pas être analysées, et le texte de remplissage
- les images : un attribut alt manquant, le poids du fichier, un fichier bien plus grand que sa taille d'affichage, une largeur et une hauteur manquantes, une image du haut de page réglée pour se charger tard, et les images qui ne se chargent pas
- les liens : cassés, redirigés, écrits en entier avec une adresse de prévisualisation, sans texte, ou qui ne fonctionnent qu'avec JavaScript

Après les constats, le résultat montre :

- **Poids de la page** : la taille du HTML, ses tokens en HTML brut, les tokens du texte de la page après conversion, et les tokens avant le début du contenu principal. Les nombres de tokens sont des estimations.
- **Ce qui a été vérifié** : combien d'images et de liens ont été vérifiés, si le HTML a été comparé à la page après exécution de JavaScript, si le site a un fichier `llms.txt`, et les types de données structurées de la page.
- **Non vérifié** : toute vérification qui n'a pas pu s'exécuter, avec la raison.

Une page de prévisualisation bloquée pour la recherche est signalée comme non indexable, parce que c'est ce que voit un robot d'exploration. Écartez ce constat quand le blocage est voulu.

Le résultat reste dans le chat. Il n'est pas enregistré dans votre [Library](../library/overview.md).

## Comparaison avec la page qu'elle remplace

Avec l'adresse d'une ancienne page, le résultat ajoute **Comparaison avec l'ancienne page** : ce que l'ancienne page contient et que la nouvelle a perdu. Cela couvre le titre, la méta-description, le H1, les titres de section, la longueur du texte, les liens internes, les données structurées et l'URL canonique, et si le chemin a changé et demande une redirection.

Dans l'application de bureau, le résultat ajoute aussi **Ce que l'ancienne page obtient aujourd'hui**, pour les 90 derniers jours :

- ses clics, ses impressions et sa position moyenne dans Google, et les recherches à protéger, quand [Google Search Console](../integrations/google-search-console.md) est connecté pour le projet
- combien de réponses d'IA enregistrées la citent, et pour quels prompts, quand le projet a des résultats de [visibilité](../visibility/overview.md) enregistrés

Une recherche est à protéger à partir de 10 clics, ou avec une position moyenne dans les 10 premières et au moins 100 impressions. Un prompt est à protéger quand l'ancienne page a été citée dans au moins 3 de ses réponses enregistrées et dans au moins 10 % d'entre elles.

Un modèle compare ensuite les deux pages. Sous **À risque sur la nouvelle page**, il n'avertit que là où la nouvelle page ne répond plus à l'une de ces recherches ou à l'un de ces prompts, quelle que soit la formulation. Un second passage du modèle vérifie chaque avertissement par rapport aux deux pages, et les chiffres d'un avertissement viennent des données, jamais du modèle. L'absence d'avertissement est un résultat normal.

Cette partie utilise le [modèle pour les tâches de rédaction](../integrations/hi-moose-mcp.md#modele-pour-les-taches-de-redaction) et compte dans l'utilisation des modèles de votre forfait. Sur un forfait géré gratuit, elle ne s'exécute que quand un [modèle local](../getting-started/settings.md#local-model) est chargé.

## Où elle s'exécute

- **Dans l'application de bureau**, la vérification s'exécute sur votre ordinateur. Il n'y a pas de limite au nombre d'exécutions.
- **Dans l'application web**, la vérification s'exécute dans le cloud de Hi, Moose. Une exécution dans le cloud saute deux vérifications d'images (un fichier bien plus grand que sa taille d'affichage, et une image du haut de page réglée pour se charger tard) et la partie sur ce que l'ancienne page obtient. Le résultat les liste sous **Non vérifié**. Les exécutions dans le cloud sont limitées pour chaque compte : 5 par minute, et 20 par jour sur l'offre gratuite ou 200 par jour sur les offres payantes.

Les requêtes portent le nom de chaque robot d'exploration, mais elles partent de Hi, Moose. Une règle du site qui autorise ou bloque un robot selon son adresse réseau n'est donc pas visible pour la vérification. Une page protégée par un mot de passe est signalée comme telle, et les autres vérifications décrivent alors le formulaire de mot de passe.

## Depuis Claude, ChatGPT et d'autres applications MCP

La même vérification est disponible pour une application connectée sous la forme de l'outil `technical_page_check`. La [référence des outils](../integrations/hi-moose-mcp/tools.md#technical_page_check) liste ses entrées et les champs du résultat.
