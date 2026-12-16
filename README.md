# eopkg-repo — Linuxon / Solus EOPKG Repository

Repository EOPKG personnel pour les paquets Solus `amv-converter`, `btrfsmgr`,
`btrfsmgr-gui`, `easy-video-compressor`, `eopkg-converter`,
`flatpak-update-booster`, `nix-manager`, `ollama-manager-qt`,
`solus-external-kernel-manager` et `unsloth-manager-qt`.

> **`deb-to-eopkg` a été retiré de ce dépôt.** Il est remplacé par
> **[`eopkg-converter`](https://github.com/Julien684/eopkg-converter)**,
> qui convertit les `.deb` **et** les `.rpm` et fournit une interface graphique
> Qt6. L'ancien dépôt `deb-to-eopkg` est archivé (lecture seule).

> **Testé de bout-en-bout sur Solus 4.9 (eopkg 5.0.0)** :
> `eopkg add-repo` + `eopkg install btrfsmgr` fonctionnent.

## ⚠️ Format des `.sha1sum` (important)

pisi lit **uniquement le hash brut** du fichier `.sha1sum` (`pisi/file.py` :
`newsha1 = sha1f.read().split("\n")[0]`). Le format GNU standard
`<hash>  <filename>` **ne marche pas** et fait échouer `eopkg add-repo`
avec "repository could not be reached" (le dépôt est alors retiré).

Le CDN Solus officiel (`cdn.getsol.us`) utilise aussi le **hash brut seul** :
```
99962ca5a93a011d385eea675137edab3cec24e9
```

## Installation du dépôt

URL publique :

```
https://raw.githubusercontent.com/Julien684/eopkg-repo/main/eopkg-index.xml
```

> Les fichiers bruts (index et `.eopkg`) sont servis par
> `raw.githubusercontent.com/Julien684/…/main/`, sans authentification.

### Commandes (eopkg 5.0)

#### Ajouter le dépôt et activer Discover / GNOME Software
```bash
sudo eopkg add-repo linuxon https://raw.githubusercontent.com/Julien684/eopkg-repo/main/eopkg-index.xml
sudo eopkg update-repo
sudo eopkg install linuxon-appstream-catalog
sudo appstreamcli refresh --source=os
```

> Le paquet `linuxon-appstream-catalog` est **indispensable** pour que les
> applications apparaissent dans Discover / GNOME Software : le dépôt seul ne
> suffit pas (Discover ne lit que le catalogue des dépôts officiels et les
> métadonnées des paquets déjà installés). Après le `refresh`, relancer
> Discover. Vérification : `appstreamcli search amv` doit renvoyer
> `fr.julien68.AmvConverter`.

#### Mettre à jour le catalogue AppStream (nouvelle application invisible)
```bash
sudo eopkg update-repo
sudo eopkg upgrade linuxon-appstream-catalog
sudo appstreamcli refresh --source=os
```

> `sudo eopkg install linuxon-appstream-catalog` répond « déjà installé » et ne
> fait **aucune** mise à jour : c'est `upgrade` qui compare les numéros de
> release. Sans cette étape, une application ajoutée récemment au dépôt
> n'apparaît jamais dans Discover, alors que `eopkg info <paquet>` la trouve.
> Vérifier la release installée : `eopkg list-installed | grep appstream-catalog`
> (elle doit correspondre à celle de l'index). Après le `refresh`, relancer
> Discover.

#### Vérifier
```bash
sudo eopkg list-repo
```
#### Installer un paquet

Un bloc par paquet ; chaque lien mène à la page du projet.

**[amv-converter](https://github.com/Julien684/amv-converter)** — convertit une vidéo en AMV pour petits lecteurs MP3/vidéo
```bash
sudo eopkg install amv-converter
```

**[btrfsmgr](https://github.com/Julien684/btrfsmgr)** — gestionnaire Btrfs (CLI)
```bash
sudo eopkg install btrfsmgr
```

**[btrfsmgr-gui](https://github.com/Julien684/btrfsmgr-gui)** — interface graphique de btrfsmgr (Qt6)
```bash
sudo eopkg install btrfsmgr-gui
```

**[easy-video-compressor](https://github.com/Julien684/easy-video-compressor)** — ré-encodeur vidéo simple : taille de fichier cible, préréglages de résolution, FPS, GPU, lecteur embarqué et découpe de scènes (clone de tinyvid, Qt6)
```bash
sudo eopkg install easy-video-compressor
```

**[eopkg-converter](https://github.com/Julien684/eopkg-converter)** — convertit un `.deb` ou un `.rpm` en `.eopkg`, avec interface graphique Qt6. **Remplace `deb-to-eopkg`** (archivé).
```bash
sudo eopkg install eopkg-converter
```

**[flatpak-update-booster](https://github.com/Julien684/flatpak-update-booster)** — télécharge les mises à jour Flatpak en parallèle (bash), avec barre de progression par paquet
```bash
sudo eopkg install flatpak-update-booster
```

**[ollama-manager-qt](https://github.com/Julien684/ollama-manager-qt)** — gestionnaire de modèles Ollama (Qt6)
```bash
sudo eopkg install ollama-manager-qt
```

**[solus-external-kernel-manager](https://github.com/Julien684/solus-external-kernel-manager)** — installe des noyaux CachyOS / Zen / Liquorix sur Solus (Qt6)
```bash
sudo eopkg install solus-external-kernel-manager
```

**[nix-manager](https://github.com/Julien684/nix-manager)** — installe et gère Nix et ses paquets sur Solus (Qt6)
```bash
sudo eopkg install nix-manager
```

**[unsloth-manager-qt](https://github.com/Julien684/unsloth-manager-qt)** — interface Qt6 pour gérer un serveur Unsloth Studio : modèles, VRAM/RAM, chargement/déchargement et mises à jour GGUF (moniteur GPU/CPU/RAM)
```bash
sudo eopkg install unsloth-manager-qt
```

**[linuxon-appstream-catalog](https://github.com/Julien684/eopkg-repo)** — métadonnées AppStream : rend les applications du dépôt visibles dans Discover / GNOME Software
```bash
sudo eopkg install linuxon-appstream-catalog
sudo appstreamcli refresh --source=os
```

#### Retirer le dépôt
```bash
sudo eopkg remove-repo linuxon
```

#### Vider le cache (après une mise à jour des .eopkg)
```bash
sudo eopkg delete-cache
```

> **Note syntaxe** : eopkg 5.0 utilise `add-repo`/`remove-repo`/`list-repo`
> (pas `repo-add`/`repo-rm`/`showrepo` des versions anciennes) et n'accepte
> que `--ignore-check`, `--no-fetch`, `--at` en options — pas de `--name`
> ni `--description`.

## Structure du dépôt

```
eopkg-repo/
├── eopkg-index.xml            ← index PISI (lu par eopkg)
├── eopkg-index.xml.xz         ← index compressé XZ
├── eopkg-index.xml.sha1sum    ← HASH BRUT (pas "hash  filename")
├── eopkg-index.xml.sha256sum
├── eopkg-index.xml.xz.sha1sum
├── eopkg-index.xml.xz.sha256sum
├── appstream/                 ← catalogue AppStream (généré) + fiches metainfo
│   ├── linuxon-main.xml.gz
│   ├── icons/<taille>/*.png
│   └── metainfo/<id>.metainfo.xml
├── tools/                     ← gen_appstream.py, build_appstream_eopkg.py, sync_index.py
├── l/
│   └── linuxon-appstream-catalog/
│       └── linuxon-appstream-catalog-1.0.0-1-1-x86_64.eopkg
├── b/
│   ├── btrfsmgr/
│   │   └── btrfsmgr-1.0.13-2-1-x86_64.eopkg
│   └── btrfsmgr-gui/
│       └── btrfsmgr-gui-1.1.2-1-1-x86_64.eopkg
└── s/
    └── solus-external-kernel-manager/
        └── solus-external-kernel-manager-0.1.1-2-1-x86_64.eopkg
```

Le chemin `<lettre>/<nom-paquet>/<fichier>.eopkg` suit la convention du CDN
officiel Solus (`cdn.getsol.us/repo/polaris/`).

## Discover / GNOME Software (AppStream)

Les applications du dépôt apparaissent dans **Discover** (KDE) et **GNOME
Software** grâce à un catalogue AppStream livré par le paquet
`linuxon-appstream-catalog`.

**Pourquoi un catalogue séparé :**

- le backend PackageKit `eopkg` de Solus ne publie **aucune** donnée AppStream
  par dépôt — `libpk_backend_eopkg.so` ne contient aucune référence à
  `appstream`/`swcatalog`, et il n'existe pas de méthode « AppStream par
  dépôt » dans PackageKit ;
- Discover / GNOME Software ne lisent que :
  1. les catalogues système `/usr/share/swcatalog/xml/*.xml.gz`, fournis par le
     paquet `appstream-catalog` de Solus, qui ne couvre que les dépôts
     officiels ;
  2. les fichiers `metainfo` des paquets **installés**
     (`/usr/share/metainfo/`) ;
- le paquet `linuxon-appstream-catalog` installe donc
  `/usr/share/swcatalog/xml/linuxon-main.xml.gz` (+ les icônes), avec un
  `<pkgname>` par composant : c'est ce lien qui associe la fiche AppStream au
  paquet eopkg et rend le bouton « Installer » fonctionnel via PackageKit.

Après installation ou mise à jour du catalogue :

```bash
sudo appstreamcli refresh --source=os
```

Vérification : `appstreamcli search btrfsmgr` (ou `appstreamcli get
fr.julien68.BtrfsManager`), puis relancer Discover.

**Régénérer le catalogue** (après ajout ou mise à jour d'un paquet) :

```bash
AS_HOST=github python3 tools/gen_appstream.py   # appstream/linuxon-main.xml.gz + appstream/metainfo/
# incrémenter RELEASE dans tools/build_appstream_eopkg.py
python3 tools/build_appstream_eopkg.py    # l/linuxon-appstream-catalog/*.eopkg
python3 tools/sync_index.py linuxon-appstream-catalog
```

> Ici, `AS_HOST=github` fait pointer les liens du catalogue (homepage, captures
> d'écran) vers `github.com/Julien684/…` et `raw.githubusercontent.com` — le
> miroir Gitea, lui, utilise `AS_HOST=gitea` (défaut) avec `depoa.julien68.fr`.

`tools/gen_appstream.py` déduit nom, résumé, catégories et icône du `.desktop`
et des icônes embarqués dans le `.eopkg` le plus récent, et prend version,
licence et textes bilingues dans `eopkg-index.xml`. Les fiches
`appstream/metainfo/<id>.metainfo.xml` produites au passage sont destinées à
être **embarquées dans chaque paquet d'application** (`usr/share/metainfo/`)
lors de sa prochaine release : un paquet qui porte sa propre fiche reste
reconnu même sans le catalogue.

## Regénérer l'index

Après avoir déposé un nouveau `.eopkg` dans le bon sous-dossier
`<lettre>/<nom>/`, régénérer `eopkg-index.xml` (et ses variantes `.xz` +
`.sha1sum`/`.sha256sum`).

**Checklist de build de l'index :**
- [ ] `eopkg-index.xml` : `<PISI><Distribution>…</Distribution><Package>…</Package>…</PISI>`
- [ ] Chaque `<Package>` contient : `Name`, `Summary`/`Description` (en + fr, en CDATA),
      `PartOf`, `License`, `<RuntimeDependencies></RuntimeDependencies>` (vide),
      `<History><Update release=…>`, `BuildHost`, `Distribution`, `DistributionRelease`,
      `Architecture`, `InstalledSize`, `PackageSize`, `PackageHash` (SHA1 du .eopkg),
      `PackageURI` (= `<lettre>/<nom>/<fichier>`, relatif à la racine du repo),
      `PackageFormat`, `<Source>` (Name/Homepage/Packager).
- [ ] `eopkg-index.xml.xz` = même contenu, compressé en XZ.
- [ ] `.sha1sum` / `.sha256sum` : **hash brut seul**, sans nom de fichier.

## Notes

- Les paquets sont construits hors dépôt Solus : aucun
  `<RuntimeDependencies>` PISI résolvable. Les prérequis sont vérifiés au
  runtime par les applications (`btrfsmgr` check `shutil.which("btrfs")`).
- Architecture : `x86_64` uniquement.
- Le texte FR dans `metadata.xml` passe par `.encode('utf-8')` dans les
  build scripts — ne jamais le faire transiter par un helper ascii-replace.

## Projets sources

| Paquet         | Gitea                                                            |
|----------------|------------------------------------------------------------------|
| amv-converter  | https://github.com/Julien684/amv-converter |
| btrfsmgr       | https://github.com/Julien684/btrfsmgr |
| btrfsmgr-gui   | https://github.com/Julien684/btrfsmgr-gui |
| easy-video-compressor | https://github.com/Julien684/easy-video-compressor |
| eopkg-converter | https://github.com/Julien684/eopkg-converter |
| flatpak-update-booster | https://github.com/Julien684/flatpak-update-booster |
| nix-manager    | https://github.com/Julien684/nix-manager |
| ollama-manager-qt | https://github.com/Julien684/ollama-manager-qt |
| solus-external-kernel-manager | https://github.com/Julien684/solus-external-kernel-manager |
| unsloth-manager-qt | https://github.com/Julien684/unsloth-manager-qt |
