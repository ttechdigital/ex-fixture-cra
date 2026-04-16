# ex-fixture-cra

Platform Fitness fixture repository for TTech Ex. This is NOT a real product —
it exists so the platform's pipeline wizard + AI can be exercised against a
representative shape (React CRA → GCS bucket + CDN) in an environment where
pipelines can be freely created, deleted, and recreated.

## Pattern
- `frontend-static-cra`
- CRA (react-scripts 5) → `build/` directory → GCS bucket + HTTP(S) LB

## What the wizard should suggest
- `deployTarget`: `bucket-cdn`
- `buildOutputDir`: `build`
- No Cloud Run service needed
