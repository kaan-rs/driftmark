<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Welcome to Driftmark. Know what changed. Keep what matters." width="100%">
</picture>

<p>
  <img src="assets/badge-rust.svg" alt="Rust" height="30">
  <img src="assets/badge-seo.svg" alt="SEO migrations" height="30">
  <img src="assets/badge-work-in-progress.svg" alt="Work in progress" height="30">
</p>

<img align="right" src="assets/mascot.png" alt="Driftmark’s little spider holding a page with a minus and a plus" width="144">

I'm building **Driftmark**, a Rust command-line tool for people moving websites. I want to see exactly which headings, image descriptions and search metadata changed between the old site and the new one.

**Planning stage.** The workspace builds and prints a status message. Crawling and comparisons are still on the [roadmap](ROADMAP.md).

<br clear="right">

## What's inside

| Path | Purpose |
| --- | --- |
| [crates/driftmark](crates/driftmark) | The command-line entry point |
| [crates/driftmark-core](crates/driftmark-core) | Home for the comparison rules |
| [fixtures](fixtures) | Two versions of one page and the differences to look for |
| [docs](docs) | Architecture decisions and a first Rust exercise |

## Run it

Use a current stable Rust toolchain with Cargo, rustfmt and Clippy.

```bash
git clone https://github.com/temrenlab/driftmark.git
cd driftmark
cargo run --locked -p driftmark
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
```

No API keys or services are required. Start with the [offline exercise](docs/first-task.md).

## Changes

See [CHANGELOG.md](CHANGELOG.md) for dated changes, newest first.

## Links

[Architecture](docs/architecture.md) · [Rust learning path](docs/learning-path.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

## Say hi

<a href="mailto:kaan@temrenlab.com"><img src="assets/badge-mail.svg" alt="kaan@temrenlab.com" height="30"></a>
