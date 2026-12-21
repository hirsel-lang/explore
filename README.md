# Explore

`hirsel.ai/explore` provides deterministic action selection and replay for
stateful Hirsel tests. The test supplies the actions available at each step.

- Use `explore.plan.generated` to select from each menu with a sequence of
  unsigned 64-bit words. An empty menu with a word left returns `Empty`.
- Use `explore.plan.exact` to replay the actions from a failing run. If a
  required action is missing from the current menu, `next` returns `Diverged`.
- Call `next` until it returns `Ok(None)` or the test stops. Call `finish` to
  detect any unused actions in an exact replay.

See [the seat example](seat_example.hirsel) for a complete test.
Run the examples, selection laws and opacity check with `hirsel test . --all --frozen --grant Tasks`.

## Replay checks

The selection law exhausts eight two-step tapes with repeated menu entries.
A refused action must leave the cursor on the same action, even when the
next menu changes order. The waiting example drives the saved regression
under the sound server before its 64 generated schedules. The late-edge
server must independently reproduce the violation with the original seed.
