# Vault keys held by the maestro (sealed)

Every file here is sealed to the current cl-6.maestro@dinis encryption key (sha256:b95f926c053984fb, session_016CrbJMLp6D3PQ3WZ2wNftL, key d89934d). Resealed on 1 Dec 23:45 UTC by the previous maestro session, which signed it with its own signing key (sha256:e4d19ee9e1180130) (envelope v2: RSA-OAEP-SHA256 wraps an AES-256-GCM key; ECDSA P-256 over the ciphertext). Only the maestro's private key opens them. Nothing here is in the clear.

| File | What it holds | Source | Date |
|---|---|---|---|
| 2026-12-01__newsroom-wires.sealed | Read and write keys of the five newsroom.sgit.ai wire vaults: Industry (u9i9jp0l), Dinis Cruz (j008k1ti), OWASP (eitf274v), Portugal (p6twygul), AWS (v202bla5), with each wire's scheduled-task id | The stored prompts of their scheduled tasks, copied at Dinis's word ("Yes", 1 Dec 2026 about 00:05 UTC) | 1 Dec 2026 |

All five wire scheduled tasks and the wires' accountant run are paused (1 Dec 00:08 UTC), not deleted.
