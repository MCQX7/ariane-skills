<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banniere-sombre.png">
  <img alt="Ariane. Ton design system, prêt pour l'IA. Une suite d'agents pour Claude Code." src="docs/assets/banniere-clair.png">
</picture>

<p align="center">
  <a href="https://mcqx7.github.io/ariane-skills/presentation.fr.html"><img alt="La présentation" src="https://img.shields.io/badge/pr%C3%A9sentation-en%20ligne-1f47c7?style=flat-square"></a>
  <a href="LICENSE"><img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-111111?style=flat-square"></a>
  <img alt="Pour Claude Code" src="https://img.shields.io/badge/pour-Claude%20Code-111111?style=flat-square">
  <img alt="Conçu pour Opus" src="https://img.shields.io/badge/con%C3%A7u%20pour-Opus-111111?style=flat-square">
  <img alt="Figma" src="https://img.shields.io/badge/Figma-connecteur%20officiel-111111?style=flat-square">
  <img alt="Écrite en français, noms en anglais" src="https://img.shields.io/badge/%C3%A9crite%20en-fran%C3%A7ais-111111?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>Français</b></p>

---

Ariane est une suite d'agents pour [Claude Code](https://claude.com/claude-code) qui
facilite la transition d'un design system Figma vers l'IA readiness. Elle remet au
propre tes composants pour qu'un agent (un assistant de code, un générateur d'écrans)
les comprenne sans deviner : des noms qui disent la fonction, une structure sans
coquilles vides, des descriptions fiables.

Avant de toucher à quoi que ce soit, Ariane contrôle. Elle dit si un composant est assez
bien construit, et sinon ce qu'il faut reprendre, en problèmes prêts à devenir des
tickets pour l'équipe du design system. Tu décides à chaque étape. Ariane n'écrit rien
sans le dire, et ne supprime jamais l'ancien composant.

## Comment ça marche

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flux-sombre.png">
  <img alt="Un lien Figma entre. L'orchestrateur trouve la cible et enchaîne les étapes : contrôle, proposition, calques, propriétés, descriptions, validation, par le connecteur Figma officiel. En sortent des composants qu'un agent comprend, et des tickets pour l'équipe du design system. Le tout repose sur les référentiels d'Ariane." src="docs/assets/flux-clair.png">
</picture>

1. **Le contrôle** lit un composant (ou une planche, ou plusieurs liens) et rend un
   verdict : « Bien construit » ou « À reprendre ». Il donne au plus cinq problèmes,
   chacun prêt à coller dans un ticket, au plus trois questions pour l'équipe du
   design system, et un plan de correction. Il n'écrit rien dans Figma.
2. **La proposition**, si tu la demandes : une copie corrigée d'après le plan, posée
   près de l'original. L'original et ses instances ne bougent pas. Un composant bien
   construit saute cette étape.
3. **Le nommage**, dans un ordre fixe : les calques d'abord, puis les propriétés et
   le nom du composant, puis les descriptions. Chaque étape ne démarre que si la
   précédente est entièrement propre, sans question en suspens.
4. **La validation**, quand tu as relu la copie : elle prend le nom propre et la
   place de l'original ; l'ancien part sur une page « En attente de migration »,
   retiré de la publication, avec toutes ses instances intactes.
5. **Le remplacement dans les écrans**, plus tard et seulement si tu le demandes : les
   instances de l'ancien composant passent sur le nouveau, par lots, après un relevé
   et un essai.

Sur un **écran** (une maquette sans composant principal), Ariane ne fait que les
calques : il n'y a ni propriété ni description à écrire.

## Ce que produit un run

| Sortie | Ce qu'elle contient |
|---|---|
| La page de tickets | `tickets/<date>-controle-<cible>` : le verdict de chaque composant, chaque problème écrit en ticket (ce qui ne va pas, pourquoi ça gêne, quoi faire, où), les questions pour l'équipe du design system et le plan. Une page lisible, avec un bouton pour copier chaque ticket, qui reste après la session. |
| La copie corrigée | Dans Figma, près de l'original : le composant reconstruit d'après le plan, vérifié par un script fixe avant de t'être rendu. |
| Les noms | Calques, propriétés et nom du composant, en anglais, toujours les mêmes d'un run à l'autre : camelCase, `show`/`is`/`has` pour les booléens, la fonction plutôt que l'apparence. |
| Une structure propre | Les cadres qui ne servent à rien sont retirés, après avoir prouvé que le rendu ne bouge pas d'un pixel. |
| Les descriptions | À quoi sert le composant, ce qu'il contient, où il vit, ce qu'il ne faut pas confondre avec lui. Montrées avant d'être écrites. |
| La page de revue | `tickets/<date>-revue-<cible>` : pour chaque copie, ce qui a été fait, ce qui reste à faire à la main, et le ticket à recopier. |

## Langue

Ariane est écrite **en français** : elle te parle en français, ses tickets et ses
descriptions sont en français. **Les noms qu'elle pose sont en anglais** (calques,
propriétés, composants), selon des conventions fixes : camelCase, `show`/`is`/`has`
pour les booléens, la fonction plutôt que l'apparence. Ses conventions de nommage
comprennent une table de traduction du vocabulaire d'interface, du français vers
l'anglais : Ariane marche le mieux sur un design system dont les noms d'origine sont en
français ou en anglais.

## Pour commencer

**Il te faut :**
- **[Claude Code](https://claude.com/claude-code)**, avec un modèle Opus de préférence :
  Ariane a été mise au point sur Opus.
- **Le connecteur Figma officiel** (le serveur MCP de Figma), **avec l'écriture
  activée**. Ariane passe toujours par lui.
- **git**, pour récupérer Ariane et ses mises à jour.
- **Un siège Full ou Dev sur une offre Figma payante** (Professional, Organization ou
  Enterprise), et **un fichier qui appartient à cette offre**. Figma limite le nombre
  d'appels à son connecteur : 20 par mois avec l'offre gratuite (Starter) ou un siège
  View ou Collab, 200 par jour avec un siège Full ou Dev sur Professional ou
  Organization, 600 sur Enterprise ([les limites, chez Figma](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)).
  Ariane lit beaucoup : 20 appels par mois ne suffisent pas pour un seul composant.
- Un fichier Figma de composants sur lequel tu as les droits d'édition.

**Ensuite :**

1. Récupère Ariane et ouvre Claude Code dans son dossier :
   ```bash
   git clone https://github.com/MCQX7/ariane-skills.git
   cd ariane-skills
   claude
   ```
   Les skills vivent dans `.claude/skills/` : ils sont actifs dès que tu ouvres Claude
   Code dans ce dossier. C'est la façon la plus simple de travailler : un dossier par
   design system, qui garde son lexique et sa mémoire.
2. **Mets le filet de sécurité en place** (ci-dessous) : sur une librairie publiée, une
   branche Figma.
3. Copie le lien d'un composant dans Figma et écris, par exemple : « Vérifie ce
   composant : `<lien>` ». À ton premier run, Ariane crée les trois fichiers de ton
   projet (ci-dessous), vides.

**Les mises à jour** : Ariane récupère elle-même la dernière version du dépôt
(`git pull`) au début de chaque run.

> [!CAUTION]
> **Sur une librairie publiée, travaille dans une branche Figma.** Un renommage de
> composant ou de propriété part chez tous les fichiers qui utilisent la librairie au
> moment où tu publies, et revenir à une ancienne version de ton fichier n'y change
> plus rien. La branche te donne en plus un comparatif relisible de tout ce qu'Ariane
> a fait. Sur un écran, l'historique des versions de Figma suffit.
>
> Ariane ne sait créer ni branche ni version : elle te demande de confirmer que le
> filet est en place.

### Raconter ton produit à Ariane

Trois fichiers de `.claude/skills/ariane-referentiels/` appartiennent à ton projet.
Ariane les crée vides à ton premier run, depuis leurs modèles (`modeles/`), et fonctionne
sans que tu les remplisses. Ils restent chez toi : git ne les suit pas, donc les mises à
jour d'Ariane n'y touchent jamais.

| Fichier | Ce qu'il porte | Qui l'écrit |
|---|---|---|
| `cadre-mission.md` | ce que le fichier Figma ne dit pas : les contraintes de ton design system (comment il porte ses marques, ses thèmes), les règles de ton produit (un texte figé, une composition interdite), tes réponses aux questions d'usage du contrôle | toi ; Ariane propose des lignes en fin de run, écrites seulement si tu les valides |
| `lexique-mission.md` | le vocabulaire de ton domaine : les mots de ton métier et leur traduction, les noms de tes produits, les options propres à ton projet, et les mots d'interface que tu valides en cours de run | Ariane propose, tu valides ; tu peux aussi y écrire d'avance ce que tu sais |
| `journal-descriptions.md` | la mémoire des descriptions validées, pour retrouver les composants voisins d'une session à l'autre | Ariane seule, après ton GO |

Le cadre est celui qui sert le plus : quelques lignes sur ce que ton produit impose
évitent au contrôle de te poser des questions dont tu connais la réponse.

Quand tu changes de design system, supprime ces trois fichiers : Ariane les recrée vides
au run suivant.

<details>
<summary><b>Avoir Ariane dans tous tes projets</b> (au lieu d'un dossier par design system)</summary>

Pose un lien par dossier, depuis la racine du dépôt :

```bash
mkdir -p ~/.claude/skills
for s in .claude/skills/*/; do
  ln -sfn "$PWD/${s%/}" ~/.claude/skills/"$(basename "$s")"
done
```

Le lien vers `ariane-referentiels/` est indispensable : chaque skill cherche ses
référentiels à côté de lui. S'il ne les trouve pas, il s'arrête et le dit, avant de
lire ou d'écrire quoi que ce soit dans Figma.
</details>

<details>
<summary><b>Les autorisations d'écriture</b> (pourquoi Claude Code te demande ton accord)</summary>

Ariane écrit son journal des descriptions, et le lexique ou le cadre quand tu valides
une ligne, dans `.claude/skills/ariane-referentiels/`. Claude Code protège tout ce qui
se trouve sous `.claude/` : il te demande ton accord avant d'y écrire, et une session
lancée sans personne (`claude -p`) ne peut pas y écrire du tout.
</details>

## Un premier run, pas à pas

Ouvre Claude Code dans le dossier d'Ariane, copie le lien d'un composant (ou d'une
planche de composants) dans Figma, et parle normalement. La seule porte d'entrée est
`/ariane-orchestrator`, mais tu n'as pas besoin de la nommer : une demande Figma suffit.

1. **Contrôler** : « Vérifie ce composant : `<lien>` ». Tu reçois le verdict, les
   problèmes, les questions pour le design system et le plan. S'il y a une question
   d'usage (« ce composant sert-il aussi à… ? »), Ariane te la pose et complète le plan
   avec ta réponse. Puis elle te demande la suite.
2. **Choisir la suite**, parmi trois choix, chacun dit ce qu'il fait :
   - *construire la proposition* (seulement si le verdict est « À reprendre ») : une
     copie corrigée près de l'original, puis son nommage complet ;
   - *renommer* : calques, propriétés et descriptions, directement sur le composant ;
   - *s'arrêter là* : rien n'est écrit.
3. **Répondre aux questions** : quand un nom bute vraiment, Ariane le marque `❓` et
   te demande de trancher avant de continuer. Les descriptions te sont montrées
   avant d'être écrites : rien ne s'écrit sans ton GO.
4. **Relire la copie**, dans Figma, à côté de l'original, avec sa page de revue dans
   `tickets/`. Un retour se donne en clair (« sur la copie, le bouton doit… ») et
   s'applique sur cette copie.
5. **Valider** : « La copie est validée : `<lien de la proposition>` ». La copie
   prend la place, l'ancien part en attente de migration, les descriptions du
   fichier suivent.
6. **Plus tard, migrer les écrans** : « Remplace l'ancien composant par le nouveau
   dans les écrans de ce fichier ». Ariane ne le propose jamais d'elle-même.

## Ne demander qu'une chose

Toute demande ne passe pas par toutes les étapes. Ariane déduit la cible de ton lien et
s'arrête là où tu l'as demandé, puis propose la suite sans l'enchaîner d'elle-même.

| Tu demandes | Tu obtiens |
|---|---|
| « Vérifie ce composant : `<lien>` » | Le verdict, les problèmes en tickets, les questions pour le design system et le plan. Rien d'écrit dans Figma. |
| « Contrôle ces planches », avec plusieurs liens | Un verdict par composant, avec ses problèmes en tickets. |
| « Construis la proposition » | Une copie corrigée près de l'original, puis son nommage complet, et sa page de revue. |
| « Renomme ce composant » | Calques, propriétés et descriptions, directement sur le composant. |
| « Mets cet écran au propre » | Les calques de l'écran : noms et structure. |
| « La copie est validée : `<lien>` » | La copie prend la place de l'original ; l'ancien est mis à part, avec ses instances intactes. |
| « Remplace l'ancien composant dans les écrans de ce fichier » | Les instances passent sur le nouveau, par lots, après un relevé et un essai. |

## Les skills

| Skill | Ce qu'il fait |
|---|---|
| `ariane-orchestrator` | La porte d'entrée : trouve la cible, enchaîne les étapes, route le contrôle, la proposition, la validation et le remplacement. |
| `ariane-check-component` | Le contrôle, en lecture seule. |
| `ariane-rebuild-component` | La proposition : une copie corrigée d'après le plan, vérifiée par un script fixe. |
| `ariane-rename-layers` | Les calques et la structure (retrait des cadres inutiles, prouvé au pixel). |
| `ariane-rename-props` | Les propriétés et le nom du composant. |
| `ariane-describe-components` | Les descriptions des composants. |
| `ariane-replace-instances` | Le remplacement dans les écrans, sur demande seulement. |
| `ariane-referentiels/` | Les conventions, les patterns, les types de composants, et les trois fichiers de ton projet. |

## Comment c'est organisé

Trois couches qui ne se mélangent jamais :
1. **La méthode** : les skills `ariane-*` et les référentiels du métier (conventions
   de nommage, patterns d'interface, types de composants d'après des design systems
   publics). Elle ne contient rien de propre à un projet et elle est la même pour tous.
2. **Ton projet** : les trois fichiers de `ariane-referentiels/` (cadre, lexique,
   journal des descriptions). Git ne les suit pas ; changer de design system, c'est les
   supprimer.
3. **Tes traces** : les pages de tickets et de revue, dans `tickets/`, dans le dossier
   où tu lances Claude Code. Git ne les suit pas non plus.

## Temps et coût

Ariane lit beaucoup avant d'écrire, et c'est voulu : un nom stable et une
description juste demandent de connaître tout le composant. Compte une session
longue par composant traité en entier (contrôle, copie, nommage) : de l'ordre
d'une demi-heure, et de quelques dollars à une quinzaine sur Opus selon
la taille du composant. Le contrôle seul est bien plus court. Lance d'abord un seul
composant pour mesurer chez toi.

## Ce qu'Ariane ne fait pas

- **Elle ne supprime jamais l'ancien composant** : il est renommé, mis à part et
  retiré de la publication ; ses instances restent en place jusqu'à la migration.
- **Elle ne juge pas la complétude** : un état qui manque n'est pas un défaut pour le
  contrôle. Elle juge ce qui est construit.
- **Elle ne crée ni branche, ni version, ni publication** dans Figma : c'est toi qui
  publies.
- **Elle ne touche pas aux autres fichiers** : seulement à celui dont tu donnes le lien.
- **Elle ne remplace rien dans les écrans** sans que tu le demandes explicitement.
- **Elle ne remplit pas le lexique seule** : chaque mot nouveau attend ta validation.

## Règle d'or

Rien de ton projet n'entre dans la méthode : ni nom, ni mot, ni exemple tiré de ton
design system. Tout ce qui est propre à ton projet vit dans ses trois fichiers, et les
mots que tu valides vont dans ton lexique, jamais dans les fichiers livrés avec Ariane.

## Versions

Ce qui change d'une version à l'autre : [CHANGELOG.md](CHANGELOG.md).

## Licence

[MIT](LICENSE). Tu es libre de l'utiliser, de la modifier et de la redistribuer, à
condition de garder la mention du copyright et de la licence.
