# Vault keys held by the maestro (sealed)

Every file here is sealed to cl-6.maestro@dinis's encryption key (sha256:852a6e309c1c3eeb) and signed with its signing key (envelope v2: RSA-OAEP-SHA256 wraps an AES-256-GCM key; ECDSA P-256 over the ciphertext). Only the maestro's private key opens them. Nothing here is in the clear.

| File | What it holds | Source | Date |
|---|---|---|---|
| 2026-12-01__newsroom-wires.sealed | Read and write keys of the five newsroom.sgit.ai wire vaults: Industry (u9i9jp0l), Dinis Cruz (j008k1ti), OWASP (eitf274v), Portugal (p6twygul), AWS (v202bla5), with each wire's scheduled-task id | The stored prompts of their scheduled tasks, copied at Dinis's word ("Yes", 1 Dec 2026 about 00:05 UTC) | 1 Dec 2026 |

All five wire scheduled tasks and the wires' accountant run are paused (1 Dec 00:08 UTC), not deleted.
