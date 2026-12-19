# Architecture

The first input is a pair of local HTML documents. Keep file handling and output formatting in the CLI. The core library should accept borrowed input and expose owned observations that outlive the parser. No parser or network runtime has been chosen.

```text
before.html ──► observations ──┐
                              ├──► ordered changes ──► report
after.html  ──► observations ──┘
```

## Decisions to preserve

- Keep order and repetition. A set of headings loses both.
- Preserve original values. Apply normalization only through an explicit comparison policy.
- Separate missing, empty and nonempty values. Record ambiguous image matches for review.
- Keep the diff deterministic. Identical input and policy should produce the same output.
- Give findings stable rule identifiers. Keep observed changes separate from severity and approval.
- Keep tests offline. Use synthetic data and reserve network access for an explicit future collection command.

Introduce new crates only when their boundaries can be tested independently.
