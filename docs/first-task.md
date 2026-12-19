# First session — where did the H1 go?

Start in `crates/driftmark-core`. Read [the example](../fixtures) and write one failing test before choosing an HTML parser.

1. Model a heading with its level and text. Preserve its position through a sequence.
2. Write a test using two hand-built sequences. Both contain one H1 named “Trail notes”. Its position changes.
3. Make the test pass. Add identical input, a repeated H2 and a missing H1.
4. Decide how to handle a heading whose text contains nested markup. Document that decision in a test before parsing HTML.

Use `cargo test --locked -p driftmark-core`. At the first checkpoint, explain why comparing a count or a map keyed by heading text loses information. Leave URLs, async code and report styling for later.
