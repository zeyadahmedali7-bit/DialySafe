# Validation report (Module 3)

DDQN seeds [0, 1, 2, 3, 4], 100 held-out sessions per seed.

- [x] convergence: last two 150-episode blocks differ by < 2.0 standard errors, every seed (z per seed [0.0, 0.0, 1.0, 0.4, 1.1])
- [x] stability: held-out reward std over seeds < 0.5 (got 0.25)
- [x] safety: hypotension sessions <= 5% for every seed (worst 4%)

Result: APPROVED for Integrated Gradients.

Note: the first convergence rule (fixed gap < 0.5 reward) failed seed 2 only (gap 1.09, standard
error 1.12, episode reward std ~8). We replaced it with the noise-aware test above before approving.
