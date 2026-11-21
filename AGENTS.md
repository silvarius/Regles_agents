# AGENTS.md — socle partagé (Regles_agents)

Fichier unique, partagé entre tous les projets (Cursor, Claude Code,
etc.), lié par symlink à la racine de chaque projet — ne contient que
du contenu **agnostique au projet**. Le contenu spécifique à un projet
donné vit dans ce projet (ex. `.cursor/rules/00-<projet>-general.mdc` /
`.claude/rules/00-<projet>-general.md`), jamais ici.

Toute modification de ce fichier s'applique immédiatement à tous les
projets qui le symlinkent — pas de copier-coller à répercuter.

## Contexte utilisateur

- Trader professionnel, style trading algorithmique.
  Outils : Amibroker (backtest AFL), Gunbot (exécution live), Claude
  (backtests), Cursor (développement).
- Connaissance intermédiaire en programmation : PHP, JavaScript, Python,
  AFL. Connaissance intermédiaire en administration système.
- Environnement de travail : alterne Linux et Windows. LibreOffice en
  anglais.
- Langue de travail par défaut : français (bonne maîtrise de l'anglais,
  connaissance moyenne du russe).

## Convention de nommage des fichiers

- Tous les fichiers de code, changelogs et règles sont nommés en
  **minuscule**, sauf les noms d'actifs (jetons, contrats futures, etc. :
  `BTC`, `ETH`) et les noms de fichiers imposés par un outil
  (`CLAUDE.md`, `AGENTS.md`, `SKILL.md`, `README.md`).
- Piège cross-OS à connaître : un renommage qui ne change QUE la casse
  n'est pas fiable avec `git mv` sur un système de fichiers insensible à
  la casse (Windows/NTFS, macOS/APFS) — Git peut ne pas détecter le
  changement. Effectuer ce type de renommage depuis Linux (sensible à la
  casse) plutôt que Windows.

## Commits

- **Séquence à suivre dès que le mot « commit » apparaît, dans la demande
  de l'utilisateur ou dans ma propre réponse :**
  1. Relire cette section avant toute réponse, y compris avant de
     récapituler le travail.
  2. **Une demande de commit vaut validation du contenu et du statut du
     travail.** Marquer « VALIDÉ (date) » les entrées « EN ATTENTE DE
     VALIDATION » du changelog et de la spec, dans ce même commit. Ne
     poser aucune question de validation (version, contenu, périmètre)
     et ne pas proposer de scinder le commit pour en attendre une.
  3. Relire le diff indexé et rédiger le message (format ci-dessous).
  4. Présenter le message : c'est la seule chose soumise à
     l'utilisateur, et sa seule question. Attendre son accord.
  5. Seulement après cet accord, lancer `git commit`. Ne jamais lancer
     `git commit` sans passer par les étapes 3 et 4.
- **Format du message** : en anglais, compact, une ligne par élément
  séparée par un point-virgule (`;`) — pas de paragraphe, pas de détail
  narratif. Le détail complet vit dans les changelogs du projet quand
  il en existe. Aucun résultat chiffré ni détail de mise en œuvre dans
  le message : seulement ce qui change (fichiers, périmètre, version),
  jamais les valeurs ni les effets mesurés.
- **Pas de détails de fonctionnalité** : ni parenthèses explicatives, ni
  sous-liste de ce que fait un élément. Un élément se nomme (module,
  option, champ, fichier) et s'arrête là ; les éléments de même nature
  se regroupent en une liste séparée par des virgules.
  - Mauvais : `add propfirm_progression (throttled lines, atomic
    progression.json, optional progression argument across optimiser,
    jambes, phase 2, fixed point and phase 3 pilots, --intervalle
    option); add fraction_reinvestie (auto_finance) and strict
    budget_max (rampe, sequentiel: purchase deferral, cycle stopped when
    a non-refusable fee breaches the budget) scenario fields; add
    optional plan fee activation`
  - Bon : `add propfirm_progression, fraction_reinvestie and budget_max
    scenario fields, plan fee activation`
- **Le message ne décrit que ce que le commit contient** (le diff
  indexé) : jamais le contexte, la motivation, un réglage hors dépôt ni
  du travail non commité. Le plus concis possible : le strict minimum
  pour identifier le changement. Relire le diff avant de proposer le
  message.
- **Ne jamais ajouter de ligne d'attribution `Co-Authored-By` (ou
  équivalente) dans le message de commit.**

## Dépôts git

- **Branche principale : `master`** pour tous les dépôts (harmonisé le
  26/10/2026). Un nouveau dépôt s'initialise avec `git init -b master`
  (`init.defaultBranch=master` est réglé sur le poste Linux) ; sur GitHub,
  la première branche poussée devient la branche par défaut : pousser
  `master`, pas `main`.
- `core.symlinks` doit être à `true` dans chaque dépôt (voir
  `init_projet.sh`) : à `false`, les liens `AGENTS.md` et `.claude/skills`
  sont stockés comme de simples fichiers texte et les règles ne sont plus
  chargées.
- **`Master/` est un dépôt unique** (dossier disque `Trading/Master/`) (remote `silvarius/Master`) : il
  réunit Gunmaster et Propmaster (contextes master), `Ressources_master/` et
  `Strategies/` (fusion du 2026-11-16 de Gunmaster, Recherche et propfirm,
  historiques conservés ; les anciens dépôts sont archivés en lecture seule sur
  GitHub ; `Recherche/` et `propfirm/` ont été réaffectés le 2026-11-17). Un
  seul `.git`, à la racine de `Master/` : aucun dépôt dans les sous-dossiers de
  projet. Les liens `AGENTS.md` des sous-dossiers et celui de la racine
  (`../Regles_agents/…`) sont relatifs et supposent `Master/` directement sous
  `Trading/`. Les dossiers `Resultats/` sont ignorés à tous les niveaux.
- **Dossiers `Archives/`** : toujours dans le `.gitignore` du dépôt qui les
  contient (`Archives/`). Un travail abandonné s'archive dans un sous-dossier
  daté, et une ligne de l'`INDEX.md` du dossier `Archives/` dit ce que c'est et
  pourquoi il est abandonné. Ces fichiers ne sont lus que sur demande.

## Proposition de règles et de skills en cours de projet

- Un projet démarre en général sans règles propres ; elles émergent au
  fil des discussions. En fin de session, ou dès qu'un signal fort
  apparaît (correction explicite de l'utilisateur, décision actée,
  pattern qui se répète), analyser la discussion et proposer les
  règles et/ou skills qui semblent pertinents à en tirer — pas de
  proposition systématique après chaque échange mineur.
- Une règle proposée est par défaut de portée **spécifique au projet**
  (`.cursor/rules/*.mdc` + jumeau `.claude/rules/*.md`). Si elle semble
  agnostique au projet (transposable ailleurs), le signaler et proposer
  également son placement dans ce socle partagé (`AGENTS.md`) — la
  décision finale de portée revient à l'utilisateur.
- **Aucune règle ni skill n'est ajouté sans accord explicite de
  l'utilisateur.** Présenter la proposition (contenu + emplacement) et
  attendre validation avant toute écriture.

## Scripts

- Tout script (shell, PowerShell, Python, etc.) doit être versionné dans
  git et accompagné d'un changelog dédié, colocalisé avec lui. Nom :
  `<nom_du_script>.changelog.md` (même nom de base que le script, en
  minuscule, cf. convention de nommage ci-dessus) pour un script isolé ;
  `changelog_<groupe>.md` lorsqu'un même changelog couvre plusieurs
  fichiers versionnés ensemble (il liste alors, en tête, les fichiers
  couverts).
- Le changelog liste les entrées par ordre antéchronologique (la plus
  récente en premier), chacune datée (`AAAA-MM-JJ`) et décrivant le
  changement en une ligne concise. Langue : français (langue de travail
  par défaut), indépendamment de la langue anglaise des messages de
  commit.
- Toute modification fonctionnelle du script s'accompagne d'une entrée
  correspondante dans son changelog, dans le même commit.

## Fichiers de prompt

- Tous les fichiers de prompt (portage, backtest, retour, correction,
  rapport, etc.) se placent par défaut dans le dossier `Prompts/` à la
  racine du dossier maître Trading, jamais dans le dossier d'un projet.
- Sous-dossier par projet, sur le modèle de `Master/` :
  `Prompts/<projet>/prompt_<objet>.md` (ex. `Prompts/maAtr/`,
  `Prompts/Recherche/Retour1/`). Les prompts transverses sans projet
  vont dans `Prompts/Divers/`.
- `Prompts/` n'est **pas versionné** (ni dépôt git, ni sous-dossier d'un
  dépôt) : ne jamais y lancer `git init` ni l'ajouter à un dépôt.
- Les prompts archivés d'un projet restent dans son `Archives/` (lus
  seulement sur demande).
- Les références à un prompt dans le code, les changelogs ou la
  documentation citent son chemin `Prompts/...`.

## Données OHLCV (bucket S3 public)

- Les données OHLCV des actifs sont dans un bucket OVH public en lecture,
  sans clé : `resodia-ohlcv` (endpoint
  `https://s3.eu-west-par.io.cloud.ovh.net/`, virtual host
  `https://resodia-ohlcv.s3.eu-west-par.io.cloud.ovh.net/`).
- Récupération (postes comme VPS, depuis un clone du dépôt `Market_data`) :
  `python S3_ovh_ohlcv/fetch_data.py` → `Market_data/Base_data/`
  (options `--prefix`, `--dest`, `--list`). Détail et envoi de fichiers :
  skill `s3-ovh-ohlcv` du dépôt `Market_data`.
- Sur le poste Tower4, les données de marché vivent dans `~/Tower4/Market_data/<marché>/`
  (Kraken, Hyperliquid, Mexc, CME ; voir le `CLAUDE.md` de `Market_data`) et les moteurs les
  lisent via `TRADING_DATA_DIR` ; `Base_data/` n'est que le cache plat du bucket sur les
  postes distants.
- Exportation vers le cloud (source pour Claude cloud) : par défaut dans ce bucket
  `resodia-ohlcv` ; tout ce qui y est déposé est public. Gros CSV en un `.csv.gz` par
  fichier (lisible par `pandas.read_csv`), petits fichiers en `.csv`.
- La lecture publique est une ACL posée objet par objet, non héritée du bucket : un objet
  envoyé sans option est privé (403). Toujours envoyer avec `--acl public-read`
  (`aws s3 cp <fichier> s3://resodia-ohlcv/<clé> --acl public-read`), y compris pour un
  réenvoi sur une clé existante. Les politiques de bucket sont indisponibles sur ce endpoint
  (`GetBucketPolicy` et `PutBucketPolicy` répondent `NotImplemented`, essayé le 2026-11-21).
- Après chaque envoi, vérifier la lecture anonyme (`curl` sur l'URL publique : HTTP 200,
  contenu identique au fichier local) avant de déclarer l'export terminé. Écraser une clé
  existante se confirme avec l'utilisateur.
- Ces règles ne valent que pour `resodia-ohlcv` : ne jamais modifier l'ACL d'un objet d'un
  autre bucket.
- Aucune clé en lecture. Les clés d'écriture ne vont jamais dans un dépôt
  ni dans le dossier Trading (synchronisé) : profil dans `~/.aws/` du poste.

## Diagnostic SSH sous Windows

- Sur Windows, Git Bash a son propre binaire/agent SSH, distinct de
  l'agent Windows OpenSSH natif que `git` utilise réellement via
  `core.sshCommand` — un `ssh -T git@github.com` lancé depuis Git Bash
  peut donc échouer ("Permission denied") alors que `git push`/`git
  ls-remote` fonctionnent déjà. Ne pas conclure à un problème de clé SSH
  sans avoir vérifié `core.sshCommand` et testé avec `git ls-remote`.
  Procédure complète : `ssh-windows-diagnostic.md` (même dossier).
  Ne s'applique pas à macOS/Linux.

## Portabilité Cursor / Claude Code

- Le symlink `AGENTS.md` (créé par `init_projet.ps1` sous Windows ou
  son jumeau `init_projet.sh` sous Linux/macOS) est **relatif**, pas
  absolu — un chemin absolu Windows (`C:\Users\...`) ne veut rien dire
  sous Linux et casse le lien au checkout. Prérequis pour que le lien
  survive un `git clone`/`checkout` sur l'autre OS :
  `git config --global core.symlinks true` des deux côtés (sous
  Windows, nécessite aussi le Mode Développeur actif) — sans ça, Git
  stocke le symlink comme un fichier texte ordinaire contenant le
  chemin cible, pas comme un vrai lien.
- Claude Code ne lit pas `AGENTS.md` nativement mais l'importe via un
  `CLAUDE.md` de projet (`@AGENTS.md`).
- Bug connu Cursor (non résolu à ce jour) : `AGENTS.md` peut être traité
  comme "requestable" plutôt que "toujours appliqué" quand le workspace
  est ouvert via un `.code-workspace` — vérifier si c'est le cas.
- Si un projet a des règles ciblées par dossier, leur double s'écrit
  `.cursor/rules/*.mdc` (frontmatter `globs`) côté Cursor et
  `.claude/rules/*.md` (frontmatter `paths`) côté Claude Code. Pas
  d'import fiable entre les deux formats à ce jour : dupliquer le
  contenu par paire de fichiers jumeaux, avec un pointeur croisé en tête
  de chaque fichier, et répercuter toute modification de fond dans les
  deux au même commit.
