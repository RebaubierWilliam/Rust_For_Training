# CLAUDE.md — Rust_For_Training

Dépôt d'**apprentissage de Rust**. À ce jour il ne contient qu'un `README.md` et le
`.gitignore` Rust standard : **aucun crate, aucun `Cargo.toml`**. Ne pas décrire ni supposer
une architecture qui n'existe pas encore.

Toolchain locale vérifiée : `cargo 1.97.1`, `rustc 1.97.1` (via rustup, `~/.cargo/bin`).

## Ce que ça change pour un agent

- **C'est un dépôt pédagogique, pas un projet.** L'objectif est de comprendre, pas de livrer
  vite. Préférer une explication du *pourquoi* (emprunt, durée de vie, `Result` contre
  `panic!`) à une correction silencieuse. Ne pas remplacer un code d'apprentissage
  maladroit mais correct par une version idiomatique sans l'expliquer.
- **Ne pas introduire de dépendance externe** pour résoudre un exercice que la bibliothèque
  standard couvre. L'intérêt de l'exercice disparaît avec le crate qui le fait à la place.
- **Ne pas mettre en place d'échafaudage lourd** (CI, workspace multi-crates, framework de
  test) tant qu'il n'y a pas de code. `/foundations:setup` viendra quand le premier crate
  existera.

## Démarrer un crate

```bash
cargo init --name <nom>        # binaire, à la racine
# ou, si plusieurs exercices cohabitent :
cargo new exercices/<nom>      # puis déclarer un [workspace] à la racine
```

## Vérification

Il n'y a pas encore de `justfile` — sans `Cargo.toml` il n'aurait rien à lancer. Dès qu'un
crate existe, **avant d'annoncer une tâche terminée** :

```bash
cargo fmt --check
cargo clippy -- -D warnings
cargo test
```

et coller la sortie. Pas de « c'est fait » sans preuve fraîche. Créer alors un `justfile`
exposant ces trois commandes sous `just format`, `just lint`, `just test`.

## Conventions

- Langue : français pour la doc et les commits ; noms de code et messages d'erreur en
  anglais, comme le reste de l'écosystème Rust.
- Branche par défaut `main`, remote `origin` sur `RebaubierWilliam/Rust_For_Training`.
