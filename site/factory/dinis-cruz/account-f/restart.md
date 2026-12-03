# How a new cl-6.maestro session takes over

1. Follow START.md in this repository: your own key (openssl, P-256 signing and RSA-4096 encryption, private halves mode 600 in your scratchpad), published as site/keys/cl-6.maestro.json alone in its commit, the old one marked superseded. Sign with it in this clone: gpg.ssh.program ssh-keygen (install openssh-client if missing), not the container's signer.
2. Read the latest handover in sessions/ (now sessions/2026-12-02-seventh/handover.md), then now.md (Waits on Dinis at the top), learnings.md, decisions/, sessions.json, cost-events.json, pending-wakes.md. Fuller history: https://maestro.agents.sovereignweb.site/factory/dinis-cruz/account-f/
3. Create your own hourly wake with the old one's prompt (get_trigger), then ask the old session to disable its wake; retitle it "[ARCHIVED, replaced <date> <time>] cl-6.maestro@dinis" and archive it after its checklist.
4. Rewrite sessions.json, now.md and agent.json; append to cost-events.json and tell both accountants. Send the key commit to cl-6.security@PrompTugal.dinis (session_016CrbJKgXxEmneR8fKwoPhS) for its post-review.
5. Tell Dinis in a few lines that you have taken over, the link to pin, and what waits on him.

## Vault key custody (3 Dec 2026, Dinis via the Editor, after 01:30Z)
The maestro is one of two custodians of vault keys (the other is cl-6.vault); Dinis holds no recovery key. The maestro keeps each envelope sealed to its own encryption key, unopened, in its scratchpad (mode 600), never in a repository. At a refresh the outgoing maestro must hand each envelope over re-sealed to the successor's published encryption key, by the hand-over step in cl-6.security's custody design (Security 412dbe5, amendment asked). Held now: vault 9m3pidg7 (the Editor's private raw-data vault), envelope received 01:31Z.
