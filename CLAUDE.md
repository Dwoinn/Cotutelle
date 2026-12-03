# Cotutelle — conventions du dépôt

Contrôle parental client/serveur en Rust. Lire `docs/CADRAGE.md` avant toute
évolution d'architecture : les décisions D1 à D11 y sont justifiées et ne se
rouvrent pas sans discussion.

## Repères

- `crates/common` : modèle, filtrage, horaires, protocole. `crates/dns` : relais
  DNS. `crates/server` : API et DNS LAN. `crates/agent` : service sur l'appareil.
  `web/` : interface SvelteKit.
- Instance de développement : `cargo run -p cotutelle-server -- --http-addr
  127.0.0.1:8087 --data-dir data/dev`, puis `scripts/dev-seed.sh`.
- L'agent se teste avec `run --dry-run` : il ne verrouille rien et ne touche
  ni à nftables ni à systemd-resolved. Ne jamais le lancer sans ce drapeau sur
  un poste de travail.
- `cotutelle-session` a ses fenêtres derrière la feature `gtk` (par défaut) :
  il faut `libgtk-4-dev` et `libadwaita-1-dev` pour compiler le workspace.
  Vérifier aussi `-p cotutelle-session --no-default-features`.
- Cible Windows (`platform/windows`, `helper/windows`, `desktop/windows`) :
  compilation croisée d'ici avec `cargo xwin clippy --target
  x86_64-pc-windows-msvc -p cotutelle-agent -p cotutelle-session
  --no-default-features --all-targets -- -D warnings` ; les essais se font
  sur une machine virtuelle Windows 11, binaire déposé dans un dossier
  partagé.

## Règles

- Langue : code et identifiants en anglais, commentaires, docs et interface
  en français.
- Workspace Cargo, édition 2024. Les dépendances sont déclarées dans
  `[workspace.dependencies]` et référencées avec `.workspace = true`.
- `cotutelle-common` ne fait aucune E/S. Tout ce qui parle au réseau, au
  disque ou à l'OS vit dans `server` ou `agent`.
- Dans l'agent, tout ce qui dépend de l'OS passe par le trait
  `platform::Platform`. Pas de `#[cfg(target_os)]` ailleurs.
- Sécurité par défaut : l'agent n'ouvre jamais l'accès en l'absence de
  politique ou de serveur (D3).
- Toute route de l'API réservée aux parents prend un extracteur `Parent` ;
  après une modification d'enfant, d'appareil, de politique ou d'exception,
  appeler `state.changed()` pour propager aux agents et au DNS LAN.
- Les services se lisent par `model::services` côté serveur et dans l'état
  reçu côté agent, jamais dans `catalog::SERVICES` : ce dernier n'est que le
  point de départ d'un catalogue que les parents modifient (D17).
- Les types de `web/src/lib/types.ts` suivent ceux de `cotutelle-common`.
- Avant de proposer un commit : `cargo fmt --all --check`,
  `cargo clippy --workspace --all-targets -- -D warnings`,
  `cargo test --workspace`, la cible Windows ci-dessus si l'agent ou
  l'assistant ont changé, et dans `web/` : `pnpm check` et `pnpm build`.

## Pratiques

- Livraison : branche dédiée depuis `develop`, PR vers `develop`
  (`gh pr create --repo Dwoinn/Cotutelle --base develop`), jamais de commit
  direct sur `main`. Le tag `v*` est posé par l'utilisateur après fusion.
- Les paquets et l'image du serveur sortent uniquement de `release.yml`
  (binaires construits en Docker contre une glibc ancienne) : un binaire
  compilé sur le poste de développement ne tourne pas sur les machines
  cibles. Une annulation des jobs d'aperçu macOS (faute de runners) marque
  l'exécution en échec sans empêcher la publication.
- Windows : les tests `#[cfg(windows)]` ne tournent qu'en CI (job `windows`
  de `ci.yml`) ou sur la VM d'essai. Binaires d'essai dans `build/windows/`
  (ignoré). Sur la VM, le service ne peut pas s'exécuter depuis un partage
  réseau (copier dans `C:\Cotutelle\`) et `nslookup` contourne la NRPT :
  tester avec `Resolve-DnsName`.
- Assistant de session sans agent réel : un faux agent (petit script
  Python) sert une socket Unix courte sous `$XDG_RUNTIME_DIR` (AF_UNIX limite
  le chemin à 108 octets) et pousse `state` / `notice` en JSON, puis
  `target/debug/cotutelle-session --socket … --icon-dir <dossier avec
  cotutelle.svg>`. Menu de l'icône par D-Bus (`com.canonical.dbusmenu`
  `Event … clicked`), champs et boutons par AT-SPI (application
  « Cotutelle »). Sous Wayland, pas de xdotool : `wtype` et `grim`.
- Aperçu web : configuration `cotutelle` de `.claude/launch.json` (port
  8087, sert `web/build`). Mettre l'onglet au premier plan (`tabs_select`)
  avant de mesurer ou capturer, sinon les animations restent figées. Pour
  des données récentes, lancer une seconde instance avec un `--data-dir`
  neuf (copier `data/dev/blocklists`) puis `scripts/dev-seed.sh <url>
  <dir>`. Sauvegarder `data/dev` avant d'y appliquer une migration.
  `scripts/screenshots.mjs` régénère les captures du README.
