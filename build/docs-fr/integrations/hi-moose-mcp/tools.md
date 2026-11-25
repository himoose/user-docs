---
source_hash: 723aeeb938523997c4657fa066cdd2d3750ab24500628df41a5032c35ce2340d
---
!!! note "Traduction automatique"
    Cette page a été traduite par IA. La version anglaise fait foi.

    [La lire en anglais](https://himoose.com/docs/integrations/hi-moose-mcp/tools/)


# Référence des outils

Chaque outil que Hi, Moose MCP propose à une application connectée, avec ce qu'il prend en entrée et ce qu'il renvoie. Vous n'appelez pas les outils vous-même : l'application choisit l'outil selon ce que vous demandez. Cette page vous dit quoi demander et à quoi vous attendre.

Chaque outil sauf `list_projects` et `get_result` prend un **projet**, par le nom affiché dans Hi, Moose. Dites le nom du projet dans votre demande quand vous en avez plusieurs, par exemple « pour le projet Acme ».

## Combien de temps ça prend

| Outil | Durée habituelle |
|---|---|
| Lister les projets, briefs, brouillons | Quelques secondes |
| Vérifier la couverture du site | Moins d'une minute |
| Trouver les pages du site | Environ une minute ; quelques minutes sur un grand site |
| Vérification de visibilité, lire une réponse | Quelques secondes |
| Liste des opportunités | De quelques secondes à une minute |
| Analyse des écarts face à un concurrent | Une à deux minutes |
| Liste du suivi, résumé de visibilité, liste des résultats | Quelques secondes |
| Vérification de la connexion Search Console, requête Search Console | Quelques secondes |
| Brief de contenu, brouillon, FAQ, points clés, image à la une | Une à trois minutes |
| Relecture de brouillon | Une à deux minutes |
| Vérification technique de page | Une à trois minutes |
| Audit AEO | Deux à quatre minutes |
| Actualisation de contenu | Trois à six minutes |
| Liens internes | Environ une minute |
| Épisode audio | 5 minutes pour court, 9 pour standard, 15 pour approfondi |

Quand un outil prend plus de temps que l'application n'attend, il répond « toujours en cours » avec un identifiant de tâche. L'application utilise ensuite `get_result` pour récupérer le travail terminé ; demandez-lui de vérifier à nouveau si elle ne le fait pas.

## Projets et Library

### list_projects

Liste les projets Hi, Moose sur lesquels vous pouvez travailler. Tous les autres outils ont besoin d'un projet, donc l'application appelle en général celui-ci en premier.

Demandez : « Liste mes projets Hi, Moose. »

### list_briefs

Liste les briefs de contenu enregistrés dans la Library pour un projet, du plus récent au plus ancien, jusqu'à 50. Utilisez-le quand vous faites référence à un brief créé plus tôt.

Demandez : « Montre les briefs enregistrés pour Acme. »

### list_drafts

Liste les brouillons enregistrés dans la Library pour un projet, du plus récent au plus ancien, jusqu'à 50.

Demandez : « Quels brouillons ai-je dans Acme ? »

### get_result

Récupère un travail démarré par un autre outil, par identifiant de tâche. Attend jusqu'à une minute qu'il se termine. L'application l'appelle d'elle-même ; vous n'en avez besoin que quand l'application dit que le travail est toujours en cours et que vous voulez qu'elle vérifie à nouveau.

## Couverture du site

### check_site_coverage

Vérifie dans la dernière exploration de votre site les pages qui couvrent déjà un ou plusieurs sujets.

| Entrée | Obligatoire | Signification |
|---|---|---|
| topics | oui | Une à quinze phrases courtes, par exemple « génération de SBOM pour Python » |
| parentTopic | non | Le sujet plus large auquel appartiennent les sujets, utilisé pour juger la couverture partielle |

Pour chaque sujet, il répond **covered**, **partial**, **uncovered** ou **unknown**, avec les URL des pages les plus proches comme preuves et la date de l'exploration vérifiée. Unknown signifie que la vérification n'a pas pu s'exécuter pour ce sujet, pas que le site ne le couvre pas.

Demandez : « Notre site couvre-t-il déjà SCA vs SAST ? »

### find_site_pages

Liste toutes les pages de la dernière exploration de votre site liées à un sujet, pour un inventaire de contenu ou un audit de ce qui existe déjà. Hi, Moose note chaque page indexée par rapport au sujet, puis un modèle vérifie chaque candidate et écarte les pages qui ne partagent qu'un mot avec lui.

| Entrée | Obligatoire | Signification |
|---|---|---|
| topic | oui | Une phrase courte, par exemple « génération de SBOM », jusqu'à 200 caractères |
| limit | non | Une liste plus courte, quand vous ne voulez que les pages les plus proches. Sans lui, vous recevez toutes les pages liées, jusqu'à 500. |
| urlContains | non | Uniquement les pages dont l'URL contient ce texte, par exemple « /learn/ » |
| includePassages | non | Renvoie aussi le passage de chaque page qui correspond le mieux au sujet. Allonge beaucoup le résultat. Par défaut false. |

Renvoie les pages liées, de la plus proche à la moins proche, chacune avec son URL, son titre, son score de similarité, son type de page et ses dates, ainsi que le nombre de pages vérifiées, si la liste a été coupée et la date de l'exploration. Utilisez plutôt `check_site_coverage` quand la question est de savoir si un sujet est couvert.

Demandez : « Liste toutes les pages que nous avons sur la génération de SBOM. »

## Contenu

### create_content_brief

Crée un brief de contenu fondé sur la recherche : objectif, audience, justification, groupes de mots-clés, structure recommandée et contraintes, à partir des résultats de recherche en direct, de l'exploration de votre site, de vos règles de marque et du Brand Truth.

| Entrée | Obligatoire | Signification |
|---|---|---|
| topic | oui | Le sujet, la question ou le titre de travail, jusqu'à 400 caractères |
| targetUrl | non | La page de votre site pour laquelle le brief est destiné |
| templateType | non | Le type de contenu : « Blog post », « Landing page », « Comparison page », « Guide » |
| guidance | non | Les exigences décidées ailleurs : angle, points à inclure, ton. Jusqu'à 4 000 caractères. |
| opportunityId | non | L'identifiant d'une ligne de `visibility_list_opportunities`. Hi, Moose sur l'appareil hôte retrouve la ligne, ajoute au brief ses preuves de l'écart et lit les pages que les moteurs de réponse ont citées pour elle. |
| referenceUrls | non | Jusqu'à 6 URL de pages que les moteurs de réponse ont citées pour ce sujet, en général les sources de cette ligne d'opportunité. Hi, Moose lit chaque page en entier et la donne au brief comme source de référence. Fonctionne sur l'appareil hôte et dans le cloud. |

Renvoie le brief en texte plus un identifiant de brief que l'outil de brouillon utilise. Enregistré dans la Library. Quand le brief part d'une opportunité, sa liste « Données utilisées » indique combien de ces pages citées ont été lues, avec le nombre de mots.

Demandez : « Rédige un brief de contenu pour un guide sur la génération de SBOM pour les équipes Python. »

### create_draft

Rédige un premier brouillon publiable à partir d'un brief, dans la voix de votre marque, fondé sur le brief, le Brand Truth et les règles de marque, avec des liens internes choisis dans l'exploration de votre site et une passe de relecture.

| Entrée | Obligatoire | Signification |
|---|---|---|
| briefId | l'un des deux | Un brief créé dans Hi, Moose |
| brief | l'un des deux | Un brief écrit ailleurs, en texte, jusqu'à 60 000 caractères |
| briefTitle | non | Le titre de travail, quand vous passez un brief en texte |
| templateType | non | Le type de contenu, quand vous passez un brief en texte |
| guidance | non | Exigences supplémentaires, jusqu'à 4 000 caractères |

Renvoie le brouillon en texte plus un identifiant de brouillon. Enregistré dans la Library.

Demandez : « Rédige l'article à partir de ce brief. » ou « Voici un brief que j'ai écrit, rédige-le pour Acme : ... »

### refresh_content

Actualise un contenu que vous avez déjà. Hi, Moose lit le contenu actuel, déduit la requête de recherche qu'il vise (ou utilise celle que vous indiquez), mène la même recherche en direct qu'un brief de contenu pour cette requête et compare les deux : ce qui fonctionne encore, ce qui paraît dépassé, les faits à mettre à jour, ce que les pages classées et citées couvrent et que votre contenu ne couvre pas, et les questions que posent les internautes auxquelles il ne répond pas.

| Entrée | Obligatoire | Signification |
|---|---|---|
| url | une des trois | La page en ligne. Le meilleur choix, car la comparaison porte alors exactement sur ce qui est publié. |
| draftId | une des trois | Un brouillon enregistré |
| content | une des trois | Le contenu actuel sous forme de texte, jusqu'à 60 000 caractères |
| title | non | Le titre, quand vous transmettez le contenu sous forme de texte |
| targetQuery | non | La question ou la requête de recherche que le contenu actualisé doit remporter, jusqu'à 200 caractères. Sans elle, Hi, Moose détecte la requête principale à partir du contenu et la nomme dans le résultat. |
| templateType | non | Le type de contenu, par exemple « Article de blog » ou « Page d'atterrissage » |
| guidance | non | Les exigences pour l'actualisation : sections à conserver, points à ajouter, ton. Jusqu'à 4 000 caractères. |

Renvoie deux éléments, tous deux enregistrés dans la Library : un brief d'actualisation (la comparaison, une liste de modifications et un brief de contenu complet pour la version mise à jour) et un brouillon révisé qui conserve la structure, la voix et les liens actuels et applique les modifications. Téléchargez le brief depuis la Library en PDF, Word ou Markdown quand vous devez justifier l'actualisation en interne.

Demandez : « Actualise https://acme.example/guides/sbom. » ou « Cet article a deux ans, actualise-le pour "outils de génération de SBOM" : ... »

### create_featured_image

Crée une image à la une pour un article, en 1200 par 630, dans votre style d'image enregistré quand il y en a un.

| Entrée | Obligatoire | Signification |
|---|---|---|
| draftId | l'un des deux | Un brouillon créé dans Hi, Moose |
| title et summary | l'un des deux | Le titre de l'article et un court résumé, jusqu'à 6 000 caractères, quand il n'y a pas de brouillon |
| styleIntent | non | Un souhait pour cette seule image : ambiance, scène, couleurs. Le style enregistré s'applique toujours. |

Renvoie l'image, un lien vers le PNG et un texte alternatif rédigé à partir de l'image terminée : il décrit d'abord l'image, puis nomme une fois le sujet de l'article, environ 125 caractères, dans la langue de l'article. Le fichier est aussi enregistré sur l'appareil hôte.

Demandez : « Crée une image à la une pour ce brouillon, lumière du soir, sans personnes. »

### create_faqs

Rédige des questions fréquentes avec leurs réponses pour un contenu, dans la voix de votre marque, plus le balisage FAQPage prêt à coller dans la page. Sur les comptes payants, les questions sont d'abord recherchées à partir du comportement de recherche réel.

| Entrée | Obligatoire | Signification |
|---|---|---|
| draftId | l'un des deux | Un brouillon enregistré |
| url | l'un des deux | Une page publiée sur votre site |
| guidance | non | Audience, questions qui doivent apparaître, ton. Jusqu'à 4 000 caractères. |

Demandez : « Rédige une FAQ pour https://acme.example/guides/sbom. »

### create_key_points

Rédige les points clés d'un contenu : des énoncés courts et citables, dans la voix de votre marque, que les moteurs de réponse peuvent reprendre.

| Entrée | Obligatoire | Signification |
|---|---|---|
| draftId | l'un des deux | Un brouillon enregistré |
| url | l'un des deux | Une page publiée sur votre site |
| guidance | non | Audience, points qui doivent apparaître, ton. Jusqu'à 4 000 caractères. |

Demandez : « Donne-moi les points clés du brouillon du guide SBOM. »

## Audits et liens

### review_draft

Relit un brouillon avant que vous le publiiez et renvoie jusqu'à cinq constats, le plus important en premier. C'est une lecture éditoriale rapide pour l'AEO, le SEO et les textes qui sonnent comme écrits par une IA. Le brouillon peut venir de n'importe où : Google Docs, Word, votre CMS ou le chat. Il convient à une personne qui pose la question dans un chat comme à un agent qui corrige le brouillon tout seul.

| Entrée | Obligatoire | Signification |
|---|---|---|
| content | oui | Le brouillon entier en texte ou en Markdown, avec son titre, ses titres de section et ses liens tels qu'ils sont écrits. Jusqu'à 300 Ko, environ 300 000 caractères ou 45 000 mots. |
| targetQuery | non | La question ou la recherche que la page doit gagner, jusqu'à 200 caractères. Sans elle, Hi, Moose en déduit une à partir du brouillon et l'indique comme déduite. |
| contentType | non | Le type de page, quand vous le connaissez : `blog-post`, `glossary-post`, `comparison-page`, `product-page`, `landing-page`, `solutions-page`, `documentation`, `case-study` ou `other`. Sans lui, Hi, Moose détecte le type à partir du brouillon. |
| metaDescription | non | La méta-description rédigée pour la page, jusqu'à 1 000 caractères. Elle est vérifiée par rapport au brouillon. |
| title | non | Le titre, quand ce n'est pas le premier titre de section du brouillon |
| outline | non | Uniquement pour un brouillon envoyé en plusieurs parties : la liste complète de ses titres de section |

Hi, Moose détermine d'abord de quel type de page il s'agit et ce que veut son lecteur, puis relit le brouillon comme ce type de page. Une page produit, une page d'atterrissage ou une page de solutions est relue comme une page de vente : il ne lui est jamais demandé d'ajouter une FAQ, un encadré de résumé ou plus de contexte. Le résultat nomme le type de contenu, indique s'il a été fourni ou détecté, et à quel point la détection est sûre. Quand la détection est incertaine, passez `contentType` et redemandez.

Passez `contentType` chaque fois que votre flux de travail le connaît déjà. Voici les valeurs :

| contentType | À utiliser pour |
|---|---|
| `blog-post` | Un article, un guide ou un texte explicatif. Un article qui compare deux approches ou deux technologies reste un article de blog. |
| `glossary-post` | Une page dont le rôle est de définir un terme |
| `comparison-page` | Une page de vente qui oppose votre produit à des concurrents nommés |
| `product-page` | Une page sur un produit ou sur une fonctionnalité d'un produit |
| `landing-page` | Une page de campagne, d'inscription, de téléchargement ou d'événement construite autour d'un seul appel à l'action |
| `solutions-page` | Une page de cas d'usage ou de secteur |
| `documentation` | Une documentation produit, un tutoriel ou un guide d'installation |
| `case-study` | Un témoignage client |
| `other` | Tout le reste, par exemple un communiqué de presse |

Il vérifie cinq choses :

- si le brouillon donne au lecteur de la requête cible ce qu'il est venu chercher
- si les réponses sont faciles à trouver et restent exactes quand elles sont citées seules
- si les affirmations importantes sont étayées
- le titre, les titres de section, le texte des liens et la méta-description quand elle est transmise
- les passages qui ne disent rien de précis ou répètent un point déjà fait

Il utilise le Brand Truth, la voix de marque et les règles de marque du projet quand ils sont enregistrés.

Seuls les constats sur lesquels un relecteur attentif insisterait sont renvoyés. Un brouillon qui n'a besoin de rien ne renvoie aucun constat, et c'est un résultat normal. Avant de renvoyer un constat, Hi, Moose vérifie que le passage cité figure mot pour mot dans le brouillon, que le texte proposé n'ajoute aucun chiffre ni lien que le brouillon ne contient pas et, lors d'une seconde lecture du brouillon entier, que le problème est réel et que la correction ne change pas ce que dit le brouillon. Un constat qui échoue à l'une de ces vérifications est écarté.

Chaque constat a les mêmes champs, pour qu'un agent puisse l'appliquer sans rien demander à personne :

| Champ | Signification |
|---|---|
| id | `F1`, `F2` et ainsi de suite, le plus important en premier |
| severity | `must_fix` ou `should_fix` |
| area | Celle des cinq vérifications à laquelle il appartient : `intent`, `answer`, `evidence`, `basics` ou `writing` |
| section | Le titre de section sous lequel se trouve le passage, ou `Title`, `Opening` ou `Meta description` |
| currentText | Le passage exact, tel qu'il est dans le brouillon. Vide quand le constat porte sur quelque chose qui manque. |
| occurrences | Combien de fois ce passage apparaît dans le brouillon. Au-dessus de 1, utilisez `section` pour trouver le bon. |
| issue | Ce qui ne va pas et ce que cela coûte au lecteur |
| action | `replace`, `delete`, `insert` ou `add_information` |
| newText | Le texte à mettre, pour `replace` et `insert` |
| informationNeeded | Pour `add_information` : ce qui manque exactement et où cela va, par exemple la source d'un chiffre |

Hi, Moose n'invente jamais une source, un chiffre ou un exemple pour clore un constat. Il ne dégrade jamais non plus un brouillon : une affirmation sans source est signalée, jamais supprimée ni atténuée. Quand l'information manquante reste introuvable, le passage reste exactement tel que le rédacteur l'a écrit.

C'est une relecture, pas une réécriture : vous recevez des constats, jamais un brouillon révisé. Il n'y a pas de score, pas de recherche en direct et pas de recherche sur les concurrents. Utilisez `run_aeo_audit` pour cela. La relecture n'est pas enregistrée dans la Library.

#### Pour les flux de travail d'agents

Le résultat revient deux fois : en texte lisible, et en JSON structuré avec un schéma de sortie publié, pour qu'un agent ou un script puisse se fier aux noms des champs. Le schéma fait partie de la liste des outils à `https://mcp.himoose.com/tools.json`.

En plus de `findings`, le résultat structuré contient :

| Champ | Signification |
|---|---|
| schemaVersion | La version de la forme du résultat. Au sein d'une même version, des champs sont seulement ajoutés, jamais supprimés ni renommés. |
| contentType | Le type de page selon lequel le brouillon a été relu |
| contentTypeSource | `given` quand vous l'avez passé, `detected` quand Hi, Moose l'a déterminé |
| contentTypeConfidence | `high`, `medium` ou `low`, pour un type détecté. Sur `low`, passez `contentType` et redemandez. |
| searchIntent | Ce que veut le lecteur : `informational`, `how-to`, `comparison`, `commercial`, `transactional` ou `navigational` |
| targetQuery, targetQueryInferred | La requête par rapport à laquelle le brouillon a été relu, et si Hi, Moose l'a déduite |
| summary | Deux phrases : ce que le brouillon fait bien et ce qui a le plus besoin d'être corrigé |
| findingCount, mustFixCount | Combien de constats ont été renvoyés, et combien d'entre eux sont `must_fix` |
| received | Ce qui est arrivé : mots, titres de section, premier et dernier titre de section |
| brandContextUsed | Lesquels du Brand Truth, de la voix de marque et des règles de marque la relecture a utilisés |
| checks | Combien de constats candidats il y avait et combien ont été écartés avant le résultat |

Un constat ressemble à ceci :

```json
{
  "id": "F1",
  "severity": "must_fix",
  "area": "evidence",
  "section": "How fast is the fix?",
  "currentText": "Acme Scan finds the issue and, according to studies, teams fix it 80% faster.",
  "occurrences": 1,
  "issue": "The 80% figure has no source, baseline or method, so a reader cannot check it.",
  "action": "add_information",
  "newText": null,
  "informationNeeded": "The source of the 80% figure, what it was compared with and how it was measured. Add it right after this sentence."
}
```

Pour appliquer les constats à un brouillon :

1. Comparez les décomptes de `received` avec le brouillon que vous avez envoyé. S'ils ne correspondent pas, une partie du brouillon n'est pas arrivée : renvoyez-le avant de modifier quoi que ce soit.
2. Prenez les constats dans l'ordre. Trouvez `currentText` dans le brouillon. C'est le texte du brouillon tel qu'un lecteur le voit, donc une barre oblique inverse que Google Docs place devant des caractères comme `_` ou `#` n'y figure pas.
3. Faites ce que dit `action` :
    - `replace` : mettez `newText` à la place de `currentText`.
    - `delete` : supprimez `currentText`.
    - `insert` : ajoutez `newText` juste après `currentText`, ou dans la section nommée dans `section` quand `currentText` est vide.
    - `add_information` : cherchez dans les sources dont vous disposez ce que nomme `informationNeeded`, et ajoutez-le à l'endroit indiqué. Quand c'est introuvable, laissez le passage exactement tel quel et signalez le constat comme ouvert, pour qu'une personne puisse décider. Ne supprimez et n'atténuez jamais l'affirmation.
4. Ne modifiez rien que les constats ne nomment pas, et n'inventez jamais une source, un chiffre ou un exemple.

Une liste `findings` vide signifie que le brouillon n'a besoin de rien sur ces vérifications. Laissez-le tel quel.

Une relecture de brouillon s'exécute sur l'appareil hôte. Sur les forfaits gérés, elle s'exécute dans le cloud de Hi, Moose quand aucun appareil hôte n'est en ligne. Une relecture dans le cloud utilise le Brand Truth et la voix de marque enregistrés pour le projet, et pas les règles de marque, qui restent sur l'appareil hôte. Le résultat indique lesquels des trois il a utilisés.

Le résultat commence par une ligne « Received » : le nombre de mots, puis le premier et le dernier titre de section de ce qui est arrivé. Comparez-la avec votre brouillon pour confirmer que l'application a tout envoyé. Un brouillon qui dépasse la limite de taille est refusé, jamais coupé. L'application l'envoie alors en plusieurs parties.

Les marques laissées par Google Docs ou Word, comme une barre oblique inverse devant certains caractères ou une première ligne vide dans un tableau, sont ignorées.

Demandez : « Relis ce brouillon avant que je le publie : ... » ou « Relis mon Google Doc "Guide SBOM" pour la requête "outils de génération de SBOM". » ou « Relis ce brouillon de page produit et applique les corrections : ... »

### technical_page_check

Vérifie le côté technique d'une page : si les robots des moteurs de recherche et des IA peuvent la récupérer, si elle peut être indexée, et ce qui ne va pas dans son HTML. Il fonctionne sur une page en ligne et sur une page de prévisualisation ou de préproduction avant le lancement. La page n'a pas besoin d'appartenir au site du projet.

| Entrée | Obligatoire | Signification |
|---|---|---|
| url | oui | L'adresse complète de la seule page à vérifier, commençant par `https://`. Jusqu'à 2 000 caractères. |
| oldUrl | non | La page existante que cette page remplace, par exemple la page en ligne qu'une page de prévisualisation refaite va remplacer. Le résultat compare alors aussi les deux pages. |

Les vérifications de la page sont des règles fixes, sans aucun modèle : la même page donne donc le même résultat. Une page sans problème ne renvoie aucun constat, et c'est un résultat normal.

Le résultat commence par deux réponses :

- **Les robots d'exploration peuvent-ils récupérer la page ?** Une ligne pour chacun de ces robots : Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot et Perplexity-User. Chaque ligne vient des règles `robots.txt` pour ce robot et d'une requête qui porte son nom.
- **La page peut-elle être indexée ?** Oui ou non, avec la raison exacte : le code de statut, une balise ou un en-tête `noindex`, `robots.txt`, ou une URL canonique qui pointe vers une autre page.

Une page de prévisualisation bloquée pour la recherche est signalée comme non indexable, parce que c'est ce que voit un robot d'exploration. Écartez ce constat quand le blocage est voulu.

Il vérifie ensuite :

- les redirections et le temps de réponse
- l'URL canonique et le sitemap
- ce qui n'existe qu'après l'exécution de JavaScript (texte, titres de section, liens, titre, URL canonique, données structurées), en comparant le HTML envoyé par le serveur avec la page chargée dans un navigateur
- le titre, la méta-description, les balises de partage, la balise de langue et la balise viewport
- le nombre de H1, l'ordre des titres de section, les données structurées qui ne peuvent pas être analysées, et le texte de remplissage
- les images : un attribut alt manquant, le poids du fichier, un fichier bien plus grand que sa taille d'affichage, une largeur et une hauteur manquantes, une image du haut de page réglée pour se charger tard, et les images qui ne se chargent pas
- les liens : cassés, redirigés, écrits en entier avec une adresse de prévisualisation, sans texte, ou qui ne fonctionnent qu'avec JavaScript
- le poids de la page pour les IA qui la récupèrent : les tokens dans le HTML brut, les tokens après conversion en texte, et les tokens avant le début du contenu principal

Chaque constat a les mêmes champs :

| Champ | Signification |
|---|---|
| id | La règle qui l'a signalé, par exemple `h1_multiple` |
| severity | `problem` ou `minor` |
| area | `crawlable`, `indexable`, `javascript`, `head_tags`, `structure`, `images`, `links`, `page_weight` ou `old_page` |
| issue | Ce qui ne va pas |
| where | L'élément, l'URL ou la valeur exacts |
| why | Ce que coûte le problème |
| next | L'étape à suivre |
| examples | D'autres endroits où le même problème apparaît |

Le résultat liste aussi ce qui a été vérifié, ce qui n'a pas pu l'être et pourquoi, et les faits de la page : titre, méta-description, URL canonique, H1, nombre de mots, temps de réponse, redirections, si le site a un fichier `llms.txt`, et les types de données structurées trouvés. Il revient en texte lisible et en JSON structuré avec un schéma de sortie publié, qui fait partie de la liste des outils à `https://mcp.himoose.com/tools.json`.

#### Comparaison avec la page qu'elle remplace

Avec `oldUrl`, le résultat liste aussi ce que l'ancienne page contient et que la nouvelle a perdu : titre, méta-description, H1, titres de section, longueur du texte, liens internes, données structurées et URL canonique, et si le chemin a changé et demande une redirection.

Quand la vérification s'exécute sur un appareil hôte, elle indique aussi ce que l'ancienne page obtient aujourd'hui, sur les 90 derniers jours :

- ses clics, ses impressions et sa position moyenne dans Google, et les recherches à protéger, quand Search Console est connecté pour le projet
- combien de réponses d'IA enregistrées la citent, et pour quels prompts, quand le projet a des résultats de visibilité enregistrés

Une recherche est à protéger à partir de 10 clics, ou avec une position moyenne dans les 10 premières et au moins 100 impressions. Un prompt est à protéger quand l'ancienne page a été citée dans au moins 3 de ses réponses enregistrées et dans au moins 10 % d'entre elles.

Un modèle compare ensuite les deux pages et n'avertit que là où la nouvelle page ne répond plus à l'une de ces recherches ou à l'un de ces prompts, quelle que soit la formulation. Un second passage du modèle vérifie chaque avertissement par rapport aux deux pages. Les chiffres d'un avertissement viennent des données, jamais du modèle. Ces avertissements ont `old_page` dans le champ area et un id qui se termine par `_at_risk`. L'absence d'avertissement est un résultat normal.

Cette partie utilise le [modèle pour les tâches de rédaction](../hi-moose-mcp.md#modele-pour-les-taches-de-redaction) et compte dans l'utilisation des modèles de votre forfait. Sur un forfait géré gratuit, elle ne s'exécute que quand un modèle local est chargé sur l'appareil hôte. Une vérification qui s'exécute dans le cloud saute cette partie et l'indique dans le résultat.

#### Où elle s'exécute et ses limites

Une vérification technique de page s'exécute sur l'appareil hôte. Quand le projet n'a pas d'appareil hôte ou que l'hôte n'est pas en ligne, elle s'exécute dans le cloud de Hi, Moose. Cela vaut pour tous les forfaits : gratuits, payants et BYOK. Une exécution dans le cloud saute deux vérifications d'images qui ont besoin de l'application de bureau (un fichier bien plus grand que sa taille d'affichage, et une image du haut de page réglée pour se charger tard) ainsi que la comparaison avec ce que l'ancienne page obtient. Le résultat nomme chaque vérification qui a été sautée.

Les exécutions dans le cloud sont limitées pour chaque compte : 5 par minute, et 20 par jour sur l'offre gratuite ou 200 par jour sur les offres payantes. Les exécutions sur un appareil hôte ne sont pas comptées. Une exécution envoie au plus 1 000 requêtes pour les images et les liens, et au plus 300 vers un même site.

Les requêtes portent le nom de chaque robot d'exploration, mais elles partent de Hi, Moose : de l'appareil hôte, ou du cloud quand aucun appareil hôte n'est en ligne. Une règle du site qui autorise ou bloque un robot selon son adresse réseau n'est donc pas visible pour la vérification. Une adresse qui contient un nom d'utilisateur ou un mot de passe est refusée. Une page protégée par un mot de passe est signalée comme telle, et les autres vérifications décrivent alors le formulaire de mot de passe.

L'outil vérifie une page par appel. Il ne juge pas la rédaction, ne note pas la page et ne lance pas de recherche en direct. Utilisez `review_draft` pour le texte et `run_aeo_audit` pour l'audit de contenu noté. Le résultat n'est pas enregistré dans la Library.

Demandez : « Lance une vérification technique de page sur https://preview.acme.example/pricing. » ou « Vérifie https://preview.acme.example/pricing par rapport à la page qu'elle remplace, https://acme.example/pricing. »

### run_aeo_audit

Lance un audit d'optimisation pour les moteurs de réponse sur un contenu : un score sur 100, des scores par catégorie (structure, extractibilité, potentiel de citation, signaux de confiance, fraîcheur, aptitude à répondre et plus), les problèmes trouvés, et des changements concrets avec le texte proposé.

| Entrée | Obligatoire | Signification |
|---|---|---|
| url | l'un des trois | Une page en ligne. Le meilleur choix, parce que les vérifications techniques comme l'accès des robots d'IA et les dates de page ne s'exécutent que sur une page en ligne. |
| draftId | l'un des trois | Un brouillon enregistré |
| content | l'un des trois | Le contenu en texte, pour une page pas encore en ligne. Jusqu'à 50 000 caractères. |
| targetQuery | non | La question ou le prompt de recherche que le contenu doit gagner, jusqu'à 200 caractères. Sans lui, Hi, Moose en déduit un. |

Sur les comptes payants, les preuves de recherche en direct sont incluses.

Demandez : « Audite https://acme.example/guides/sbom pour la requête “SBOM generation tools”. »

### find_internal_links

Planifie les liens internes d'un contenu à partir de l'exploration de votre propre site. Renvoie deux listes : les pages vers lesquelles ce contenu devrait pointer, chacune avec le texte d'ancrage à utiliser, et les pages existantes qui devraient ajouter un lien vers ce contenu, chacune avec le texte d'ancrage à utiliser sur cette page. Les pages déjà liées dans un sens ou l'autre sont exclues.

| Entrée | Obligatoire | Signification |
|---|---|---|
| url | l'un des trois | Une page de votre site, en ligne |
| draftId | l'un des trois | Un brouillon enregistré |
| content | l'un des trois | Le contenu en texte, jusqu'à 50 000 caractères |
| title | non | Le titre, quand vous passez le contenu en texte |

Les résultats couvrent les pages explorées jusqu'ici et nomment la date de l'exploration. Les pages publiées depuis la dernière exploration ne sont pas incluses.

Demandez : « Planifie les liens internes pour le brouillon du guide SBOM. »

## Visibilité dans la recherche IA

### visibility_check_topic

Répond à « apparaissons-nous dans la recherche IA pour X » à partir des résultats de visibilité que Hi, Moose a enregistrés. Posez la question avec vos propres mots ; Hi, Moose la rapproche des prompts suivis, dans n'importe quelle langue.

| Entrée | Obligatoire | Signification |
|---|---|---|
| question | oui | Le sujet ou la question, jusqu'à 400 caractères |
| lookbackDays | non | Combien de jours de résultats enregistrés lire. Par défaut 90. |
| engine | non | Seulement ce moteur, par son nom, par exemple « ChatGPT » |

Renvoie, par moteur, si la marque a été mentionnée ou citée lors de la dernière exécution et lors d'une exécution antérieure, les taux de mention et de citation sur la période, un court extrait de la dernière réponse où la marque est apparue, les prompts rapprochés, et les autres marques vues. Chaque extrait porte un identifiant de réponse pour l'outil suivant. Les résultats couvrent les prompts suivis sur les moteurs suivis seulement, jamais toute la recherche IA. Il lit les résultats enregistrés et ne lance jamais de nouvelles vérifications.

Demandez : « Apparaissons-nous dans la recherche IA pour la génération de SBOM ? »

### visibility_get_answer

Récupère une réponse enregistrée par son identifiant de réponse : le prompt, le moteur, la date, si la marque a été mentionnée ou citée, les sources listées par le moteur, les notes du correcteur et le texte complet de la réponse. Le texte est ce que le moteur a écrit à ce moment-là.

Demandez : « Montre-moi la réponse complète de ChatGPT pour ce résultat. »

### visibility_list_opportunities

Renvoie la file de travail classée que Hi, Moose construit à partir des résultats de visibilité enregistrés, les mêmes lignes que l'onglet Opportunités. Chaque ligne nomme l'écart exact, la prochaine étape en une phrase, la priorité avec ses raisons, la constance de l'écart d'une exécution à l'autre, l'effort, le statut fixé par l'équipe et un identifiant d'opportunité.

| Entrée | Obligatoire | Signification |
|---|---|---|
| lookbackDays | non | Jours de résultats enregistrés à lire. Par défaut 7, comme l'onglet Opportunités. Au plus 90. |
| limit | non | Lignes à renvoyer, les meilleures d'abord. Par défaut 10, au plus 25. |
| action | non | Un seul type de ligne : `create-coverage`, `improve-page`, `earn-inclusion`, `correct-description` ou `investigate-change` |
| priority | non | `high`, `medium` ou `low` |
| includeClosed | non | Renvoyer aussi les lignes marquées terminées, écartées ou reportées. Par défaut false. |
| opportunityId | non | Un identifiant venant d'un résultat précédent. Renvoie les preuves complètes de cette seule ligne au lieu de la liste. |

Les cinq types de ligne : **create-coverage** (aucune de vos pages ne répond à un prompt que les concurrents gagnent), **improve-page** (une de vos pages est citée ou est la plus proche, mais la marque est absente ou classée derrière), **earn-inclusion** (une page tierce citée par les moteurs nomme des concurrents mais pas vous), **correct-description** (les réponses répètent une affirmation sur la marque qui demande vérification) et **investigate-change** (la marque était nommée ou citée avant et ne l'est plus).

Demandez : « Sur quoi devrions-nous travailler pour la recherche IA cette semaine ? » puis « Montre-moi les preuves pour la première. »

### get_gap_analysis

Compare la visibilité de votre marque dans la recherche IA à celle d'un concurrent suivi sur une période, à partir des réponses que Hi, Moose a enregistrées. C'est le même rapport que le bouton Analyse des écarts sur la ligne d'un concurrent dans Visibilité, Concurrence. Il lit les résultats enregistrés et ne lance jamais de nouvelles vérifications.

| Entrée | Obligatoire | Signification |
|---|---|---|
| competitor | oui | Le nom ou le domaine du concurrent. Il doit faire partie des concurrents suivis du projet. |
| period | non | Une date de début et une date de fin, `from` et `to`, au format YYYY-MM-DD. Par défaut, les 7 derniers jours, la période sur laquelle s'ouvre l'écran Visibilité. |
| project | non | Facultatif quand votre compte n'a qu'un seul projet. |

Renvoie la part de voix des deux marques, la fréquence à laquelle chacune est nommée dans les réponses, la part des mentions et la part des citations, la part de voix par moteur, les sujets où le concurrent est nommé plus souvent, les sources citées dans les réponses qui nomment le concurrent et pas vous, et une liste d'actions classées par priorité. Chaque action a une priorité, l'action, la raison avec ses preuves, un type (créer une page, améliorer une page, obtenir des mentions ou protéger), le sujet, les moteurs et les sources. Ce sont les mêmes colonnes que l'export Excel et CSV de l'application. Quand Hi, Moose a un outil pour ce travail, l'action le nomme aussi : un brief de contenu pour une nouvelle page, une actualisation de contenu pour une page à retravailler, ou une FAQ ou des points clés à ajouter à une page. Le résultat se termine par un lien qui ouvre le rapport dans Hi, Moose.

Si le concurrent n'est pas suivi, aucun rapport n'est créé. L'outil renvoie les concurrents suivis pour que l'application puisse vous demander lequel vous vouliez dire. Le rapport fait partie des offres payantes, y compris les offres payantes où vous apportez votre propre clé OpenRouter. Sur une offre gratuite, aucun rapport n'est créé et l'outil le dit, avec un lien vers les offres.

Demandez : « Où en sommes-nous face à Globex dans la recherche IA ? »

## Données de visibilité pour les rapports et tableaux de bord

Trois outils renvoient les données de visibilité enregistrées en JSON structuré avec un schéma de sortie publié, pour qu'un Skill, un script ou un tableau de bord puisse se fier aux noms des champs. Ils acceptent les mêmes filtres que l'écran Visibilité de Hi, Moose. Chaque chiffre couvre les prompts suivis sur les moteurs suivis, les jours où des exécutions ont eu lieu, jamais toute la recherche IA.

### visibility_list_tracked

Liste ce que le projet suit et les valeurs exactes que les deux autres outils acceptent comme filtres : chaque prompt suivi avec son identifiant, ses sujets, ses moteurs et s'il est de marque ou non ; les sujets et moteurs avec le nombre de prompts ; les concurrents suivis ; le nom de la marque, les alias et les domaines possédés ; la planification des exécutions ; et la période des réponses enregistrées (premier et dernier jour, réponses enregistrées, moteurs et sujets vus). L'application appelle cet outil en premier quand vous nommez un sujet, un moteur, un prompt, une page ou un concurrent.

Demandez : « Que suivons-nous dans la recherche IA pour Acme ? »

### visibility_get_summary

Renvoie les chiffres derrière le tableau de bord Visibilité pour une période.

| Entrée | Obligatoire | Signification |
|---|---|---|
| from, to | non | La période au format AAAA-MM-JJ. Par défaut, les 30 derniers jours. Au plus 400 jours. |
| lookbackDays | non | Longueur de la période quand from n'est pas donné. Par défaut 30. |
| topics, engines, prompts | non | Seulement ces sujets, moteurs ou prompts, avec les valeurs exactes de `visibility_list_tracked`. Un nom de moteur simple comme « ChatGPT » inclut aussi sa variante local-fetch. |
| promptType | non | `branded` (le prompt nomme la marque, un alias ou un domaine possédé) ou `non-branded` |
| pages | non | Seulement les prompts dont les réponses ont cité l'une de ces pages, puis tous les moteurs de ces prompts. Accepte des URL de page ou des domaines sans chemin comme `example.com`, de votre site ou de tout autre |
| sentiment | non | `positive`, `mixed`, `neutral` ou `negative`. S'applique aux réponses où la marque a été mentionnée. |
| narrative | non | `aligned`, `partial` ou `drifted`, le verdict narratif par rapport au Brand Truth Profile |
| featureParity | non | `accurate`, `needs-review`, `inaccurate` ou `not-applicable` |
| mentioned, cited | non | true ou false, pour ne garder que les réponses qui mentionnent ou citent la marque, ou seulement celles qui ne le font pas |
| competitor | non | Seulement les réponses qui mentionnent ce concurrent, par son nom |
| citationsList | non | Pour le bloc `citations` : `both` (par défaut), `domains` ou `pages`. Demandez une seule liste pour faire tenir plus de lignes dans un résultat |
| citationsLimit | non | Pour le bloc `citations` : combien de lignes de chaque liste renvoyer par appel, les plus citées d'abord. Par défaut 50, jusqu'à 150 |
| citationsOffset | non | Pour le bloc `citations` : ignore ce nombre de domaines et de pages, pour parcourir les listes complètes. Utilisez le `nextOffset` de l'appel précédent |
| minCitations | non | Pour le bloc `citations` : seulement les domaines et pages cités au moins ce nombre de fois sur la période |
| citedDomains | non | Pour le bloc `citations` : les chiffres exacts pour ces seuls domaines et leurs pages, même s'ils sont rarement cités |
| mergeEngineVariants | non | Pour le bloc `citations` : compte la variante en récupération locale d'un moteur sous le nom simple du moteur dans les chiffres par moteur. Par défaut true |
| sections | non | Quels blocs renvoyer : `totals` (toujours), `engines`, `topics`, `prompts`, `trend` (par jour), `competitors` (part de voix, par moteur et sujet, pages d'où les concurrents sont cités, prompts gagnés par les concurrents), `citations` (pages et domaines cités par les moteurs, pages possédées signalées), `mentions` (chaque marque nommée, avec rang et sentiment). Par défaut totals, engines et topics. |
| compare | non | true renvoie aussi les totaux de la période de même longueur immédiatement avant |
| compareFrom, compareTo | non | Une période de comparaison personnalisée |

Chaque bloc porte le nombre de réponses, combien étaient indisponibles, les comptes de mentions et de citations, les taux de mention et de citation, le rang moyen de la marque, et les comptes de sentiment, de narration et de parité des fonctionnalités. Les taux sont des fractions des réponses ; les réponses indisponibles en sont exclues.

Demandez : « Donne-moi le résumé de visibilité de septembre comparé à août, par moteur et par sujet. » ou « Part de voix face aux concurrents pour le sujet SBOM, 90 derniers jours. »

### visibility_list_results

Liste les réponses enregistrées, une ligne par prompt, moteur et exécution, de la plus récente à la plus ancienne, avec les mêmes filtres que le résumé.

| Entrée | Obligatoire | Signification |
|---|---|---|
| from, to, lookbackDays, topics, engines, prompts, promptType, pages, sentiment, narrative, featureParity, mentioned, cited, competitor | non | Les mêmes filtres que `visibility_get_summary` |
| fields | non | `compact` (par défaut) ou `full`. Full ajoute les raisons de l'évaluateur, les sources listées par le moteur, chaque marque nommée avec son rang et son sentiment, et un court extrait de la réponse. |
| sort | non | `newest` (par défaut) ou `oldest` |
| pageSize | non | Lignes par page. Par défaut 50, au plus 200. |
| cursor | non | Le `nextCursor` de la page précédente, avec les mêmes filtres |

Chaque ligne porte l'identifiant de la réponse, la date, l'identifiant de l'exécution, le moteur, le sujet, le prompt, de marque ou non, si la marque a été mentionnée et citée, son rang, la page citée, les verdicts de sentiment, de narration et de parité des fonctionnalités, et les concurrents mentionnés et cités. L'identifiant de réponse fonctionne avec `visibility_get_answer` pour le texte complet.

Demandez : « Liste toutes les réponses des deux dernières semaines où un concurrent a été nommé et pas nous, sous forme de tableau. » ou « Exporte les résultats Perplexity d'octobre dans une feuille de calcul. »

Le schéma de sortie de chaque outil fait partie de la liste des outils que le serveur publie à `https://mcp.himoose.com/tools.json`, vous pouvez donc le transmettre à l'assistant qui écrit votre Skill ou votre script.

## Google Search Console

Deux outils lisent les données de performance dans la recherche Google de la propriété Search Console connectée au projet dans Hi, Moose. Search Console doit être connecté sur l'appareil hôte du projet, dans Hi, Moose sous **Connexions**. Consultez [Google Search Console](../google-search-console.md) pour savoir comment le connecter. L'appareil hôte demande les données à Google à chaque demande, les chiffres sont donc à jour. Le résultat transite par l'enregistrement de tâche comme le résultat de tout autre outil, comme décrit sur la [page de sécurité](security.md). Rien n'est modifié dans Search Console. Toute personne de l'équipe qui peut utiliser Hi, Moose MCP pour le projet peut lire ces données.

Ce sont des chiffres de la recherche Google, pas de la recherche IA, gardez-les donc séparés des chiffres de visibilité. Les deux outils renvoient du JSON structuré avec un schéma de sortie publié.

### search_console_get_status

Indique si Search Console est connecté pour le projet sur son appareil hôte. Il prend le projet et rien d'autre.

Quand Search Console est connecté, il renvoie la propriété, la date du jour, le premier jour avec des données (environ 16 mois en arrière), le dernier jour dont les chiffres sont définitifs, et les dimensions, types de recherche, opérateurs de filtre et champs de tri autorisés. Quand il n'est pas connecté, il indique quoi faire dans Hi, Moose pour le connecter. Il ne demande rien à Google.

Demandez : « Search Console est-il connecté pour Acme ? »

### search_console_query

Exécute une requête de performance de recherche. Il prend les mêmes champs que l'API Search Analytics de Google, plus trois ajouts qui s'exécutent sur l'appareil hôte : la comparaison, le tri et la fusion des URL qui ne diffèrent que par une partie `#`.

| Entrée | Obligatoire | Signification |
|---|---|---|
| startDate, endDate | oui | La période au format YYYY-MM-DD |
| dimensions | non | Comment regrouper les lignes : `query`, `page`, `date`, `country`, `device`, `searchAppearance`. Laissez vide pour les totaux seulement. `date` donne une tendance par jour. |
| searchType | non | `web` (par défaut), `image`, `video`, `news`, `discover` ou `googleNews` |
| dimensionFilterGroups | non | Des filtres au format de Google : chaque filtre a une dimension, un opérateur (`equals`, `notEquals`, `contains`, `notContains`, `includingRegex`, `excludingRegex`) et une expression de 4 096 caractères au plus. Tous les filtres doivent être satisfaits. Les expressions régulières utilisent la syntaxe RE2. |
| aggregationType | non | `auto` (par défaut), `byPage` ou `byProperty` |
| dataState | non | `final` (par défaut) ou `all`, qui inclut les jours récents dont les chiffres changent encore |
| rowLimit | non | Lignes à renvoyer. Par défaut 100, jusqu'à 25 000. Un résultat contient environ 850 Ko ; quand les lignes ne tiennent pas, elles sont coupées et `nextStartRow` indique où reprendre. |
| startRow | non | Lignes à ignorer, pour la pagination |
| compare | non | true compare avec la période de même longueur juste avant |
| compareStartDate, compareEndDate | non | Une période de comparaison personnalisée |
| sortBy | non | `clicks` (par défaut), `impressions`, `ctr`, `position` et, avec une comparaison, `clicksChange`, `impressionsChange`, `ctrChange`, `positionChange` |
| sortDirection | non | `desc` (les plus grands d'abord, par défaut) ou `asc`. Par défaut `asc` pour position. |
| mergePageFragments | non | true ajoute les lignes comme /page#section à /page. Nécessite la dimension page. |

Renvoie les lignes, chacune avec ses clés (une valeur par dimension), les clics, les impressions, le CTR sous forme de fraction (0.042 correspond à 4,2 %) et la position moyenne (plus elle est basse, mieux c'est). Avec une comparaison, chaque ligne porte aussi les chiffres précédents, la variation, et si elle est apparue dans les deux périodes ou dans une seule, de sorte qu'une requête qui a disparu reste dans la liste. Le résultat porte aussi les totaux de Google pour toute la période et les filtres, les totaux de la comparaison et leur variation, le nombre de lignes lues, un `nextStartRow` pour la pagination et des notes sur toute limite qui s'applique au résultat.

Bon à savoir :

- Google exclut des lignes les requêtes rares pour protéger les personnes qui cherchent, donc la somme des lignes est inférieure aux totaux. Utilisez les totaux pour les chiffres d'ensemble.
- Les chiffres d'un jour deviennent définitifs environ trois jours plus tard.
- Search Console conserve environ 16 mois de données.
- Le tri, la comparaison et la fusion lisent les 25 000 premières lignes que Google renvoie pour chaque période, que Google classe par nombre de clics, les plus cliquées d'abord. Le résultat indique quand Google avait plus de lignes et le nombre maximal de clics qu'une ligne non lue peut avoir.
- Une comparaison ne peut pas être combinée avec la dimension `date`.
- Quand les lignes sont regroupées ou filtrées par page, Google compte séparément chaque page affichée dans une recherche, donc les totaux sont plus élevés que ceux de toute la propriété.
- Les valeurs de pays sont des codes à trois lettres comme `usa`. Les valeurs d'appareil sont `DESKTOP`, `MOBILE` et `TABLET`.

Demandez : « Quelles ont été nos 20 premières requêtes Google le mois dernier pour Acme ? » ou « Quelles requêtes ont perdu le plus de clics sur les 28 derniers jours par rapport aux 28 jours précédents ? »

Le schéma de sortie des deux outils fait partie de la liste des outils que le serveur publie à `https://mcp.himoose.com/tools.json`.

## Audio

### create_audio

Crée un épisode « écouter cet article » : une conversation parlée à deux voix sur le contenu, rendue en MP3 et hébergée par Hi, Moose, plus l'extrait HTML du lecteur intégrable.

| Entrée | Obligatoire | Signification |
|---|---|---|
| url | l'un des trois | Une page en ligne |
| draftId | l'un des trois | Un brouillon enregistré |
| content et title | l'un des trois | L'article en texte, de 1 200 à 200 000 caractères, avec son titre |
| length | non | `short` (environ 4 minutes), `standard` ou `deep`. Par défaut short. |
| hostVoice, guestVoice | non | Deux voix différentes. Par défaut Sulafat et Fenrir. |
| language | non | Langue de la narration. Par défaut : la langue du contenu. |
| focus | non | Ce sur quoi la conversation doit se concentrer, jusqu'à 500 caractères |
| theme, layout, color, showTitle, customTitle, showTranscript, hideAttribution | non | L'apparence du lecteur, voir plus bas |

La [page des réglages audio](https://himoose.com/hi-moose-mcp/audio/) vous permet d'écouter chaque voix, de choisir la durée, la langue et l'apparence du lecteur, et de copier une ligne de réglages à coller dans le chat. Pendant le rendu de l'épisode, l'appareil hôte ne travaille sur rien d'autre. Si le résultat dit que l'épisode est toujours en cours de rendu, l'outil suivant le récupère quelques minutes plus tard.

Demandez : « Transforme https://acme.example/guides/sbom en audio, court, avec Zephyr et Charon. »

### get_audio_embed

Renvoie l'extrait du lecteur pour un épisode existant, avec une nouvelle apparence quand des champs du lecteur sont passés. L'audio n'est pas rendu à nouveau. C'est aussi le moyen de récupérer un épisode qui était toujours en cours de rendu.

| Entrée | Obligatoire | Signification |
|---|---|---|
| audioId | oui | L'identifiant de l'épisode |
| theme | non | `dark`, `light` ou `auto`. Par défaut dark. |
| layout | non | `full` ou `compact`. Par défaut full. |
| color | non | Couleur d'accent en hexadécimal, par exemple `#5688b0` |
| showTitle, customTitle | non | Afficher une ligne de titre, ou définir la vôtre |
| showTranscript | non | Afficher le bouton de transcription. Par défaut true. |
| hideAttribution | non | Masquer la ligne « Audio by Hi, Moose ». Offres payantes seulement. |

Demandez : « Donne-moi le lecteur compact clair pour cet épisode. »

## Ce que les outils ne peuvent pas faire

Ils ne peuvent pas modifier les réglages ni les membres de l'équipe, changer ce que Hi, Moose suit, lancer des analyses de visibilité, modifier quoi que ce soit dans Google Search Console, ni rien supprimer. Pour les tableaux de bord et l'automatisation, utilisez la [Hi, Moose API](../developer-api.md).
