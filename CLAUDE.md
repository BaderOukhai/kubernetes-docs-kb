# Documentation officielle de Kubernetes : guide pour les agents IA

Cette base contient **toute la documentation officielle de Kubernetes** (kubernetes.io/docs), en anglais, pour **Kubernetes v1.37**. C'est un instantané du dépôt `kubernetes/website` (branche `main`, commit `0458d99` du 1er décembre 2026), converti du format Hugo en Markdown lisible : les shortcodes sont résolus, les fichiers d'exemple YAML sont recopiés dans les pages qui les utilisent, et tous les liens pointent vers kubernetes.io.

Bader s'en sert pour **apprendre Kubernetes** (il vise un poste DevOps/SRE). Réponds en français, mais cherche avec les termes anglais de la doc.

## Couches (lire de haut en bas, s'arrêter dès qu'on peut répondre)

| Couche | Taille | À quoi elle sert |
|---|---|---|
| `00_MAP.md` | ~3k tokens | Les 6 sections et leurs sous-parties, avec le nombre de pages et les points d'entrée clés. À lire en premier. |
| `GLOSSARY.md` | ~25k tokens | Les 162 termes du glossaire officiel (définition courte + longue, alias, lien). **Grep, ne pas le lire en entier.** Idéal pour « c'est quoi X ? ». |
| `maps/<section>.md` | 1k–40k tokens | La liste complète des pages d'une section, en arbre, avec la description officielle de chaque page. `maps/reference.md` est gros : grep. |
| `docs/<chemin>.md` | 1k–120k tokens | Les 1 553 pages de la doc. Chaque page commence par son titre, son URL kubernetes.io, son type (concept, task, tutorial, reference) et sa description. |
| `EXAMPLES.md`, `examples/<chemin>.md` | petit | Les 429 fichiers d'exemple (YAML surtout), avec les pages qui les utilisent. |

**Ne pas lire :** `_build.json` (métadonnées pour le code, gros).

## Les sections

- `docs/concepts/` : **comprendre**. Ce qu'est un objet, pourquoi il existe, comment il marche. Première source pour expliquer.
- `docs/tasks/` : **faire**. Une opération précise, pas à pas (« Configure a Pod to Use a PersistentVolume »).
- `docs/tutorials/` : **apprendre en construisant**, de bout en bout (Kubernetes Basics, StatefulSet, sécurité…).
- `docs/setup/` : installer un cluster.
- `docs/reference/` : **l'exact**. Champs d'API (`kubernetes-api/`, 162 pages générées), options de `kubectl` (`kubectl/generated/`) et des binaires (`command-line-tools-reference/`, dont les ~490 feature gates), `kubeadm` (`setup-tools/`), labels/annotations/taints connus, ports, types de configuration (`config-api/`).
- `docs/contribute/` : contribuer au site kubernetes.io. **À ignorer**, sauf question sur ce sujet.

Correspondance URL ↔ page : `https://kubernetes.io/docs/a/b/` = `docs/a/b.md`, ou `docs/a/b/_index.md` si c'est une section (ou `index.md` pour quelques pages-dossiers).

## Procédure de recherche

1. **Définition rapide** : `base_read GLOSSARY.md` avec `grep` sur le terme (ex. `PersistentVolumeClaim`, `Namespace`).
2. **Trouver les pages** : `base_search` avec 2–3 mots-clés **anglais** de la doc, en restreignant au besoin (`prefix: "docs/concepts/"` pour comprendre, `"docs/tasks/"` pour faire, `"docs/reference/"` pour un champ ou une option exacte). Sinon, `00_MAP.md` puis `maps/<section>.md`.
3. **Lire** la page concept pour le pourquoi, puis la page task pour le comment. Les grosses pages (`reference/instrumentation/metrics.md`, `kubernetes-api/core/pod-v1.md`, la liste des feature gates…) se lisent par `grep` ou par plage de lignes, pas en entier.
4. **Vérifier un champ, une valeur par défaut, une option** dans `docs/reference/` avant de l'affirmer.
5. **Citer** : le titre de la page et son URL kubernetes.io (ligne « Source » en tête de page), avec la section si utile.

## Règles pour répondre

- **Version.** Tout est vrai pour **v1.37**. Les mentions *Feature state: `Kubernetes vX [alpha|beta|stable|deprecated]`* indiquent depuis quand une fonctionnalité a ce statut. Une fonctionnalité alpha est désactivée par défaut (feature gate) : le dire. Si Bader utilise une autre version (k3s, cluster managé), le signaler quand ça change la réponse.
- **Rester dans la doc.** Si la doc ne couvre pas un point (outils tiers comme Helm, ArgoCD, Cilium en détail…), le dire, et marquer clairement tout ajout extérieur comme tel.
- **Contenu tiers.** Les passages marqués « links to third party projects » renvoient à des projets que Kubernetes ne maintient pas.
- **Pédagogie.** Bader apprend : partir du problème que résout le concept, s'appuyer sur ce qu'il connaît (Linux, Docker), une idée à la fois. La doc concepts donne souvent le « pourquoi » : s'en servir.
- **Exemples.** Les YAML des pages viennent de `examples/` et sont fonctionnels ; les reprendre plutôt que d'en inventer.

## Mettre à jour

La base est **générée** : ne pas modifier `docs/`, `maps/`, `00_MAP.md`, `GLOSSARY.md`, `EXAMPLES.md` ou `examples/` à la main. Pour une nouvelle version :

La source de la base est le dépôt privé GitHub `BaderOukhai/kubernetes-docs-kb` (branche `main`), qui contient aussi les scripts de génération dans `_tools/` (non importés dans Progress).

1. `git clone --depth 1 --filter=blob:none --sparse https://github.com/kubernetes/website.git` puis `git sparse-checkout set content/en/docs content/en/examples content/en/includes i18n data/releases layouts/shortcodes`.
2. `python3 convert.py <website> <sortie>` (`_tools/convert.py.txt`), puis `python3 build_index.py <sortie> <commit> <date>` (`_tools/build_index.py.txt`).
3. Mettre à jour la version et le commit dans ce guide, pousser le résultat dans `BaderOukhai/kubernetes-docs-kb`, puis réimporter avec `base_import` (base `kubernetes-docs`, url `https://github.com/BaderOukhai/kubernetes-docs-kb/archive/refs/heads/main.zip`, mode `replace`).
