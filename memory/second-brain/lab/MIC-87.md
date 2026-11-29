# MIC-87: Audit done tasks: what is really committed, pushed, built and live (Second Brain project)

- Project: Second Brain
- Status: done
- Priority: medium
- Agent: Principal Skinner

- Updated: 2026-11-17

## Request

REPORT ONLY: do not change code, do not commit, do not push, do not restart anything, do not run git checkout/stash/reset. Leave every working tree exactly as you find it.

Why: tasks were marked done while their work may never have been committed, pushed, built or restarted. Michele needs the real picture before approving any push.

Scope: every task of the Second Brain project in status done (MIC-5..MIC-16, MIC-80, MIC-81 and any other). Get the list with:
programs/bin/bigmike-lab task list --project "Second Brain" --status done
Repositories involved: /home/beedme/data/workspace/second-brain (memory, wiki, scripts) and /home/beedme/data/workspace/second-brain-app (the Memory app: Explorer, Import and Staging, Viewer, Settings). Some tasks touch the bigMike side of the memory API; for those also check /home/beedme/data/workspace/personal-assistant/programs, but do not duplicate the bigMike audit (MIC-86) beyond a one-line note.

For EACH done task:
1. Read what it claimed: programs/bin/bigmike-lab task show KEY (description, conversation, run summary).
2. Find the work in git in the relevant repository: git log --all --oneline --grep="KEY"; the files named in the description; git status --short.
3. Committed? Give the sha. Pushed? git fetch first, then git branch -r --contains <sha>. Never force anything.
4. Built and restarted/deployed after the commit? Compare commit time with the build output mtime (dist) and the running process or deployment time; if not determinable, write unknown and say why.
5. Live now? Check the public deployment if reachable (memory.beedme.online) and the local app; if a check would need credentials or a browser, say so instead of guessing.
6. Classify: LIVE / DONE-NOT-LIVE (committed, not shipped) / PARTIAL (some work uncommitted) / NOT-DONE (no trace) / UNKNOWN (reason).

Deliverable, in the task: a short summary at the top (counts per class) and one Markdown table with columns: KEY | Task | Claimed | Repo | Commit | Pushed | Built/deployed | Live now | Missing. Then a section "To ship" grouping what is still missing by repository, with the exact commands that would be needed (do not run them).

Acceptance: every done task appears in the table or is listed with the reason it cannot be checked; every verdict is backed by a sha, a timestamp or command output. Close with status in_review and a report of what you did not check.

## Last report of the agent

(none)
