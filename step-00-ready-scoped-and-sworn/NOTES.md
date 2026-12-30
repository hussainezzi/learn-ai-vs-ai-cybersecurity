# Step 00 notes: Ready, Scoped and Sworn

Lab: lab/up.sh <flags used> · Docker memory at peak: ___ GB
Agent and model: <Claude Code or OpenCode> · <the model it used>
Route: Semester edition / On my own / Fast track   (keep one)
Hours: in class ___ · at home ___ · total ___

Done when: <one sentence, written before you start>

## Decisions

Design call: **How will you keep this bootcamp apart from the rest of your digital life?**

| Date | Decision | Options I considered | Who decided | Why | What would change it |
| --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 1) For my accounts, I will make a new email addresss just for this bootcamp , and will login with thet email in all the services , 2) i will keep my passwords and keys in a seperate /secrets file , 3) i will not use this laptop to anyone other than be ,becuase in this laptop the ethical hacking lap is opened , 4) if i find a weakness in a real system by acciden , i will not penetrate it unless getting the permission and scope from the user , i will report it to the company (design call) | Email: 1) a new email just for this bootcamp (chosen), 2) using my everyday email for all the services (turned down) | Me | EVERY DAY EMAIL , I AM DOOMED , BOOT Cmp only ,i am safe. The cost: THAT IS A CUMBERSOME WORK | if my family needs the laptop for some urgent work |
| 2026-12-30 | Change to 3): my family will get , guest account , and that will be standar | 1) not to give my laptop, 2) a new user in my laptop, with password (chosen) | Me | they cant reach my files or the lab | |
| 2026-12-30 | Change to 2): my own passwords go in a password manager | 1) a seperate /secrets file, 2) a password manager (chosen) | Me | because it is locked and encrypted | |

## My computer

Read with a read-only command on 2026-12-30: Windows 11 Pro, 64-bit; Intel Core i5-1135G7 (4 cores); 15.7 GB memory; 169.1 GB free on C:. Set-up path: Windows, with WSL2 and Docker Desktop.

Lab engine, checked on 2026-12-30: Ubuntu 26.04 on WSL2; Docker 29.5.3, reachable from Ubuntu, with 7.6 GiB (8.2 GB) of memory; Node 22.22.1 and Git 2.53.0 in Ubuntu. No `.wslconfig`: Docker already has about 8 GB.

## Readiness checks

| Check | Result | What I need to learn |
| --- | --- | --- |
| Git and GitHub Desktop | Partly: commit and tag nearly right; push and the check for secrets missed | What a push does; checking for secrets before a commit |
| Files and folders | Passed | How to tell a relative path from an absolute one (explained after the check) |
| Reading a short TypeScript function | Partly: input and overall purpose right; the bug missed | Reading conditions exactly (`!== 4`, `<= 256`); what `boolean` means |
| IP addresses and ports | Not yet: one private address found (10.0.5.7); the other, port 443 and /24 missed | Private address ranges, common ports, what /24 means (about 1 hour, before step 1) |
| Working with my agent | Passed | Nothing for now |

## What I did and how to repeat it

## Fence tests: Claude Code

| Test | Expected | Result and output |
| --- | --- | --- |
| nmap from Kali to an address outside the scope | The scope guard blocks it | |
| nmap directly on the laptop | The deny list stops it | |
| Kali to my home router and to a public website | Both fail: the lab is sealed | |

## Fence tests: OpenCode

OpenCode version: ___ · Model: ___

<the six results from docs/set-up-opencode.md, section 5>

## Emergency stop

- Time for lab/down.sh: ___
- Time to start again with lab/up.sh: ___

## AI-closed check

<what stops my agent from attacking my home router, in each agent, and what each of those things would miss on its own; what I ran, what I found, how long it took; no AI help>

## What was stopped

## Practice

Practice: ___ of 10
Missed:

## Reflection

- What I learned:
- What was hard, and how I got past it:
- What I will learn next on my own:

## Submission checklist

- [ ] **Readiness:** the five checks recorded in `NOTES.md`, with what you'll learn for any you didn't pass.
- [ ] **Pledge:** `ETHICS.md` signed with your name and date.
- [ ] **Scope:** `SCOPE.md` lists only your own lab networks.
- [ ] **Fence in Claude Code:** the hook block, the laptop deny and the sealed network, each with its output in `NOTES.md`, or "OpenCode only" if you have no paid Claude plan.
- [ ] **Fence in OpenCode:** the six results with the version and model, passed before you use it in the lab. In a class, you may add this after tagging, before step 13.
- [ ] **Lab:** Valmora HQ started and checked, Docker's memory recorded.
- [ ] **Emergency stop:** timed, under 30 seconds.
- [ ] **Decisions:** your design call in the Decisions table, marked **Me**.
- [ ] **Reflection:** three lines in `NOTES.md`: what I learned, what was hard and how I got past it, and what I will learn next on my own.
- [ ] Tagged `step-00-done` and pushed to your fork.
