


# Branching strategy
main	Production‑ready code. Every commit on main is tagged and deployable.	Direct commits forbidden. Only merges from develop via pull request.
develop	Integration branch for ongoing work. All feature branches merge here.	Must pass all CI checks (lint, unit tests, RAGAS evaluation) before merging.
feature/*	New features, bug fixes, experiments.	Branch from develop. Merge back to develop via PR after review (self‑review is fine).
release/*	Preparation for a new release (version bump, final docs).	Branch from develop. Merge to main and back to develop after tagging.
hotfix/*	Urgent fixes for production.	Branch from main. Merge to main and to develop after fix.


# Semantin Versioning.


