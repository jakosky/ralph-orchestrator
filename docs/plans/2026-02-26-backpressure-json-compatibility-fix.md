# Backpressure JSON Compatibility Fix Plan

## Summary
Implement a compatibility-safe parser upgrade so backpressure-gated events (`build.done`, `review.done`, `verify.passed`) accept both plain-text and JSON-object payloads. Keep plain-text canonical in guidance while preserving JSON support.

## Scope
- Add JSON parsing support in `EventParser` for:
  - `parse_backpressure_evidence`
  - `parse_review_evidence`
  - `parse_quality_report`
- Keep existing plain-text parsing behavior unchanged.
- Add unit and integration tests for JSON payloads.
- Update built-in event-writing guidance to clarify that text is canonical for gated events but JSON is accepted.

## Implementation Outline
1. Add helper functions for payload decoding and value normalization in `event_parser.rs`.
2. Update the three parser functions to attempt JSON-object decoding first, then fall back to existing text parsing.
3. Add parser unit tests for JSON pass/fail/partial cases.
4. Add event-loop integration tests that write JSON payload objects to JSONL and verify gate behavior.
5. Update `hatless_ralph.rs` event-writing section to clarify canonical style and accepted alternatives.

## Acceptance Criteria
- `build.done` JSON payloads with valid fields no longer trigger synthetic `build.blocked`.
- Invalid JSON-gated payloads still trigger the same blocking behavior as invalid text payloads.
- `review.done` and `verify.passed` JSON payloads are validated equivalently to text payloads.
- Existing text-based tests remain green.
- New tests cover the previously failing real-world payload shape.
