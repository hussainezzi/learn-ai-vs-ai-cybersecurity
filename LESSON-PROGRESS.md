# Lesson progress

The teacher's bookmark. It isn't graded and it isn't evidence.

- **Step:** 00, Ready, Scoped and Sworn
- **Finished:** ethics talk; computer check (Windows 11, 16 GB, path: WSL2 and Docker Desktop); `NOTES.md` created with headings; all four parts of the design call talked through
- **Also finished:** the design call is in the Decisions table, in the learner's words (typed in by the teacher; the learner finds Notepad hard)
- **Also finished:** the design call is committed and, by the look of it, already pushed
- **Also finished:** first argument on the design call; the learner added a separate standard account for family (new row in the table) and says it is set up
- **Also finished:** checked that the family account is standard and can't open the learner's folder; the learner signs in with fingerprint and PIN
- **Also finished:** instruction 2; own passwords go in a password manager (new row), lab secrets stay in `lab/secrets/`
- **Readiness:** check 1 partly passed (ask again later: what a push does, what to look for before a commit); check 2 passed
- **Also:** check 3 partly passed (the bug was missed; a hint was given about the largest number a part can hold)
- **Also:** check 3's bug understood after a hint; check 4 not passed yet (private ranges, port 443 and /24 to learn before step 1, go slowly in Milestone 1)
- **Also finished:** instruction 3; check 5 passed
- **Pledge:** all eight rules talked through (rule 8 needed a hint: only the system's owner can give permission)
- **Also finished:** instruction 4; the learner signed `ETHICS.md` (not committed yet)
- **Scope:** knows "if it's not on the list, don't touch it"; can't yet tell whether an address is inside a network such as `10.66.0.0/16` (missed three times; teach it again another way, before the fence tests)
- **Also finished:** instruction 5; knows what the scope guard does and that it reads `SCOPE.md`
- **Lab engine so far:** WSL2, Ubuntu and Docker Desktop (29.5.3, running, 7.6 GiB of memory) are already installed; no `.wslconfig` yet
- **Inside Ubuntu 26.04:** Git is there; Docker is reachable (WSL integration turned on and checked); Node 22.22.1 installed. Docker already has about 8 GB, so no `.wslconfig` for now (look again before Wazuh, step 14)
- **Next:** instruction 6: the learner commits and pushes from the Windows folder; then clone the fork inside Ubuntu (`~/code/`), add it to GitHub Desktop, and open a new Claude Code session there. From then on, use only the Ubuntu copy. Before the final commit, ask for the last column ("What would change it") of the two newer rows
- **Settle before any real key exists:** a top-level `secrets` file is not git-ignored; `lab/secrets/` is
- **Later in this step:** the fork is in the Windows folder; the set-up guide wants it inside Ubuntu (instruction 6)
- **Check again later:** a missing password isn't permission; only the learner's own lab, even if someone else agrees; what `.gitignore` does and doesn't protect; report an accidental finding without testing more
