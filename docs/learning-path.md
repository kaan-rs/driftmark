# Rust learning path

Follow the [roadmap](../ROADMAP.md) at your own pace.

## Local pages

Start with the [heading exercise](first-task.md). Sketch what a parser owns and what the comparison function can borrow. Try representing missing, empty and populated attributes with an option. Which distinctions survive trimming?

Compare a positional diff with a longest common subsequence on a page that gains a single heading at the top. Count the spurious changes. Try repeated titles and decide how to break ties. Explore Myers’ diff algorithm only after recording a baseline for time and peak memory.

## Snapshots

Draw redirects as a directed graph. Trace a chain, a self-loop and two chains with a shared suffix. Decide when a visited URL means a cycle. Test that shuffling the input leaves the serialized report unchanged.

Compare in-memory indexes with SQLite using the same synthetic dataset. Record load time, lookup time and peak memory before picking a storage format.

## Collection

Use a local test server with slow responses, redirects and temporary failures. Write down the maximum simultaneous requests and retry budget before introducing async tasks. Measure both limits during cancellation and restart. Verify that no request leaves the allowed origins.
