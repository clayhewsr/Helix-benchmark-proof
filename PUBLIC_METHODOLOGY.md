# Public-Safe Methodology

## Benchmark
- MMLU-Pro
- locked stratified 500-question pilot

## A/B Configuration
- A: base model (gpt-4.1-mini)
- B: same base model plus frozen Omnion no-loop orchestration

## Controls
- identical question set and order
- identical provider/model settings
- answer keys isolated until scoring
- no chain-of-thought persistence in public artifacts
- no tuning/retry based on outcomes

## Integrity Proof
- lock hash and manifests included
- frozen implementation hashes included
- provider failure and invalid output counters included

This package intentionally omits private architecture code and protected benchmark content.
