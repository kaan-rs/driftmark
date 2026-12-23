<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Driftmark · Site migration checks in Rust" width="100%">
</picture>

<p>
  <img src="assets/badge-1.svg" alt="Rust" height="30">
  <img src="assets/badge-2.svg" alt="SEO" height="30">
  <img src="assets/badge-3.svg" alt="Planning" height="30">
</p>

Driftmark is a Rust CLI project for checking what changes when a website moves. The workspace is in planning. Automated comparisons and crawling are still on the [roadmap](ROADMAP.md).

## Features

- Run a small CLI that reports the current project status.
- Inspect two local HTML fixtures with documented differences.
- Follow a guided Rust exercise for the first comparison rule.

## Installation

Use stable Rust with Cargo. No API keys or services are required.

```sh
git clone https://github.com/kaan-rs/driftmark.git
cd driftmark
cargo build --locked --workspace
```

## Usage

```sh
cargo run --locked -p driftmark
```

The command prints a planning notice. Open the [sample pages](fixtures/README.md) to compare headings, metadata and image descriptions by hand.

## Documentation

[First exercise](docs/first-task.md) · [Architecture](docs/architecture.md) · [Learning path](docs/learning-path.md) · [Contributing](CONTRIBUTING.md) · [Changes](CHANGELOG.md) · [Security](SECURITY.md) · [MIT license](LICENSE) · [Mascot](assets/mascot.png)

[Repository standard](https://github.com/kaan-rs/kaan-rs/blob/main/docs/repository-standard.md)
