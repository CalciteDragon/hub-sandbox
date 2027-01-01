# Task 201: Spanish greeting — sandbox local fallback

Project: [project-sandbox PR #5](https://github.com/CalciteDragon/project-sandbox/pull/5). Task: [hub issue #5](https://github.com/CalciteDragon/hub-sandbox/issues/5). Exact project head `733250c097682cfa0e6e6bd00b7430fff993aeb3`; base `f36a8f45eb84ba471cb8f6c5364f07f40c4828b5`.

**Requirements: 4/4 met in independent static review · final tests: 3/3 passed in a fresh isolated guest · review: passed, zero findings.** This is synthetic local subscription-adapter evidence, not actual Claude cloud trigger or production approval.

## Change and proof

- Default greeting remains `greet("Sam") == "Hi, Sam!"`.
- Spanish greeting now returns `¡Hola, Sam!` from `greet("Sam", language="es")`.
- Unsupported language raises `ValueError`.
- Existing test preserved; Spanish test added before implementation; implementation kept the test file byte-identical, then fix added unsupported-language test.

## Before / after evidence (CLI task, no visual UI change)

- Tests-only `c6ad18515ec9459529edd48cf952e4cfa46be70d`: existing test OK, new Spanish test produced the intended unsupported-keyword TypeError, two tests discovered, exit 1. This was the expected test-first outcome, not a green build.
- Build `fb93cb1629388a4ae77308aa50dc640450ca687b`: both tests passed in separate fresh guest, exit 0.
- Fix `733250c097682cfa0e6e6bd00b7430fff993aeb3`: actual isolated unittest results:
  - test_greets_by_name — OK
  - test_greets_in_spanish — OK
  - test_unsupported_language_raises_value_error — OK
  - Ran 3 tests; OK; exit 0.
- Each guest passed 13 boundary checks, and complete disposable cleanup was verified.

No screenshots are applicable to this command-line task. The independent local reviewer checked the exact source/diff and commit history, confirmed 4/4 requirements statically and no findings; the final runtime was verified separately. The original local test-first/build/fix phases are preserved as one PR. No code was executed on a credentialed host.

## Decision scope

This report is information, not an approval or an instruction. Any test check or merge is limited to the disposable sandbox under separately established owner delegation. No fresh personal approval or production pilot is claimed. No private project, credential, implementation environment detail or real user data is included.
