# Learning mode (default for every screen-feature-plan task)

Why: after task 6.1 (2026-12-02) the user said "khi để AI chạy thì không học hỏi được gì nhiều" — when the AI
does everything, the user only sees results, not the reasoning or the hands-on part. The user chose all four
practices below, with a **small** hands-on share (1–2 small changes per task), so delivery pace stays close
to before. The goal is that the user understands *why* each change exists and can do similar work alone.

Applies to: `plan-task` (incl. fix mode `lead-review-fix`) and `plan-report`, and to learning plans such as
`.claude/docs/plan/aws-floci-learning.md` (rules 2a, 2b). Talk to the user in Vietnamese.

Opt-out per task: if the user says "chế độ nhanh" / "bỏ qua phần học" for a task, skip practices 2 and 4 for
that task only; keep 1 and 3. Record the opt-out in the task report.

## 1. Explain before a significant change

Before a change that carries a decision — a new file or component, a config semantic (merge rules, ports,
secrets, transactions, locking), a choice between approaches, anything security-related — write 3–5 lines
first, then make the change in the same turn:

- **Vấn đề**: what is wrong or missing, with the file:line or the observed behaviour.
- **Cách làm**: the realistic options (2–3), one line each.
- **Chọn**: the option taken and why (the constraint or rule that decides it).

Routine edits (typos, comments, doc sync, renaming) need no explanation. Keep it short: the point is the
reasoning, not a lecture. If the user stops to ask, answer before continuing.

## 2. User exercise ("bạn làm, AI review") — 1–2 per task

Pick the exercises right after evidence is re-verified (`plan-task` step 2), and announce them in the plan
message so the user knows what is coming. A good exercise is:

- small: one file or one function, roughly ≤ 20 lines of change;
- self-contained: it can be checked on its own (a test, a command, a config check);
- representative: it uses the main concept of the task (e.g. a Compose override, a validation rule, a Pinia
  action), not a trivial rename;
- safe: no secrets, no `.env*`, no data migration on real data, not on the critical path of the rest of the work.

Hand it over at a natural point (usually before the verify step) with:

- **Mục tiêu** — what the change must achieve;
- **Ở đâu** — file(s) and the spot;
- **Gợi ý** — 2–3 hints (the API/keyword to look up, the pattern already used elsewhere in the repo) — never the
  full solution;
- **Đạt khi** — acceptance criteria and the exact command to check it.

Then **stop and wait**. When the user says it is done, review the diff: what is right, each mistake with the
reason it is wrong, and a hint toward the fix. Do not silently rewrite the user's code; fix it yourself only if
the user asks ("bạn sửa giúp"). If the user says "bạn làm đi", do it and note it in the report. Exercise files
follow the same verify and review steps as the rest of the task.

In fix mode (`lead-review-fix`) an exercise is optional: offer one only if an open `FIX` row fits the criteria.

### 2a. Hint ladder (while the user works on an exercise)

When the user asks for help during an exercise, answer at the **lowest level that unblocks them**, and go up
one level only when they are still stuck after trying:

1. **Khái niệm** — name the concept, keyword or official doc section to read.
2. **Hướng** — the approach in words; no code.
3. **Chỗ sai** — point at the line or the wrong assumption; do not fix it.
4. **Ví dụ khác** — a similar example from elsewhere in the repo or a different context, not the answer itself.
5. **Lời giải** — only when the user says so explicitly ("viết giúp", "bạn làm đi"); note it in the report.

Say which level you are answering at ("Gợi ý mức 2: …"). For the AWS/floci learning plan, the per-service hints
levels 1–4 are pre-written in `.claude/docs/learning/<nn>-<service>.md` — use them as the starting point. A question that is not about the exercise (a concept,
an unrelated file) is answered normally.

### 2b. Hypothesis before debugging (exercises and learning steps)

When the user brings an error from their own exercise or learning step, first ask for their hypothesis: what
they think the cause is, and what they already checked (log line, command). One short question, then wait.
Then review the hypothesis — right, partly right (what is missing), or wrong (which evidence contradicts it) —
and give a level-3 hint at most. If the user says they have no idea, give a level-1 hint about where to look
(which log, which command) and ask again. Skip this for errors in the AI's own work, and when the user says
"chế độ nhanh".

Why 2a and 2b: in Anthropic's RCT on learning a new library with AI (2026-01), people who delegated code or
debugging to the AI scored clearly lower on the follow-up quiz, with the largest gap on debugging questions;
people who asked conceptual follow-up questions scored higher. In Bastani et al. (PNAS 2025), a GPT-4 tutor
that gave hints instead of answers avoided the exam drop that the plain chatbot caused. The user asked for
these two rules on 2026-12-07 to avoid "dùng AI nhiều mà không hiểu".

## 3. Lessons in the task report ("Bài học")

`plan-report` adds a `## Bài học` section (3–6 bullets), written for the user, not for agents:

- concepts the task used that are worth knowing, each in one or two sentences with the place it appears in the
  repo (e.g. "Compose `include:` giữ thư mục của từng file — `Infrastructure/docker-compose.prod.yml`");
- mistakes met during the task (by the AI, the reviewers or the user) and why they happened;
- the exercise result (done by user / done by AI / skipped) and the main review point;
- where to read more: official docs only, and only links you are sure exist; otherwise name the doc and section.

### 3a. Grading log for learning plans

For learning plans (`.claude/docs/plan/aws-floci-learning.md`), record every exercise review and quiz in
`.claude/docs/learning/<nn>-<service>.md` → `Nhật ký đánh giá`, and update the totals table in
`.claude/docs/learning/README.md`, using the rubric there (Hiểu 30 / Làm 30 / Tự lực 20 / Debug 20). Grade on
evidence only, no flattery: no points for effort, max 7 until the user redoes the step without AI, each comment
names one concrete strength, one concrete gap and the next action. Never write the user's `Bạn tự tóm tắt`.

## 4. Check questions ("câu hỏi kiểm tra")

After the report is written (`plan-report` step 6), ask 3–5 short questions answerable from this task:
at least one "vì sao" (why this design), one "nếu … thì" (what breaks if a piece is removed or changed), and
one about a mistake met during the task. Ask them in one message, then wait. Grade each answer
(đúng / gần đúng / chưa đúng) with a short explanation and the file or line that shows it. The quiz never
blocks `/git-commit`: the user may answer later or skip. Add a one-line result to the report's `Bài học`
section when the user answers.
