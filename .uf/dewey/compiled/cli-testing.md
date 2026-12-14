---
topic: cli-testing
tier: draft
compiled_at: 2026-12-14T11:12:23Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - cli-testing-20261026T230306-jay-flowers
  - cli-testing-20261026T230315-jay-flowers
  - cli-testing-20261027T133636-jay-flowers
---

# cli-testing

## Testing deprecated Cobra flags

Calling `MarkDeprecated` sets the pflag flag’s `Hidden` field to `true`, so neither the flag nor its usage string appears in `--help` [cli-testing-20261026T230306-jay-flowers]. Keep the usage string accurate for maintainers even though users will not see it in help [cli-testing-20261026T230306-jay-flowers].

Cobra emits the deprecation notice during flag parsing, not in the command’s `RunE`, so calling the run function directly cannot test the notice [cli-testing-20261026T230315-jay-flowers]. To assert the notice, pass the deprecated flag, call `root.SetOut(&buf)` before `root.Execute()`, and check the buffer, as `TestInitCmd_ForceDeprecationNotice` does in `cmd/replicator/init_test.go` [cli-testing-20261026T230306-jay-flowers, cli-testing-20261026T230315-jay-flowers]. Use a separate direct-run test to verify that the deprecated flag is a no-op [cli-testing-20261026T230315-jay-flowers].

## Capturing command output

`root.SetOut(&buf)` captures Cobra-layer output such as deprecation notices, help, and usage errors; it does not redirect process stdout [cli-testing-20261027T133636-jay-flowers]. The deprecation notice is capturable because pflag writes it to the FlagSet output, which Cobra buffers in `flagErrorBuf` and reprints through `Command.Print` to `OutOrStderr` [cli-testing-20261027T133636-jay-flowers]. Output written by `RunE` through `fmt.Println` or a styles writer bound to `os.Stdout` bypasses the buffer [cli-testing-20261027T133636-jay-flowers].

In replicator’s init smart-sync PR (2026-10-26), both Cobra-level tests captured output, but they could assert only the `--force` deprecation notice, not the required `updated .opencode/<path>` message, because `runInit` rendered through `ui.NewStyles(os.Stdout)` [cli-testing-20261027T133636-jay-flowers]. During review, map each acceptance criterion that says the CLI renders or prints something to a named test that asserts that text in captured output; tests that assert only framework notices or help do not cover command rendering [cli-testing-20261027T133636-jay-flowers]. To make rendering testable, inject an `io.Writer` into the command’s options struct (go pack AP-003) and pass a buffer in tests, following the writer-passing pattern used by `writeDocs(&buf, reg)` in `docs_test.go` [cli-testing-20261027T133636-jay-flowers].
