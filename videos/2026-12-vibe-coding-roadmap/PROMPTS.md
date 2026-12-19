# Vibe coding roadmap: the prompts

Copy each prompt with its copy button and swap the parts in [brackets] for your own project.

[Download the roadmap PDF](./vibe-coding-roadmap.pdf)

## 1. Requirements

Before the first line of code, write down what you are building and who it is for. Wherever this document has a gap, the AI fills it with a guess.

```text
I want to build this software: [your idea in one sentence].
Don't write any code yet. Interview me about these four topics, one question at a time, and wait for my answer after each one:
1. What problem it solves.
2. Who the users are and what each of them can do.
3. Which features are in the first version, and what is left out.
4. When each feature counts as done.
When there are no gaps left, write everything to PRD.md. Write each feature's "done" rule so that it can be tested.
```

## 2. Architecture

Most software has three layers: the frontend the user sees, the backend that holds the rules, and the database that stores the data. Know which layer each job belongs to.

```text
Read PRD.md. Don't write code yet.
Suggest a simple architecture for the first version and write it to ARCHITECTURE.md:
1. A tool for the frontend, the backend and the database, each with a short reason.
2. The database tables and how they relate.
3. A list of the app's rules, and which layer enforces each one.
Important rules, like [the same slot can't be booked twice], must be enforced in the backend and the database, not only on the page.
If you are unsure between two options, give me the pros and cons of both and let me choose.
```

## 3. Implementation

Don't ask for the whole project at once. Build one feature, try it, and once it works, commit it to Git.

```text
Read PRD.md and ARCHITECTURE.md.
Build only this feature: [feature name]. Don't touch the other features.
When you finish, tell me which files changed and how I can try it. Then wait.
When I say it works, commit just this change to Git with a clear message.
```

**If a new change breaks something:**

```text
Show me the latest Git commits and tell me up to which commit [feature name] still worked.
Ask for my approval before you roll anything back.
```

## 4. Testing

The new feature can work fine and still have broken an old one. Automated tests show you that after every change.

```text
Using the "done" rules in PRD.md, write automated tests for [feature name].
Test the normal case and the failure cases too, for example [booking a slot that is already taken].
Then run all of the project's tests, not just the new ones, and show me the real output.
If a test fails, don't delete it or make it easier. Tell me where the problem is.
```

## 5. Debugging

When something breaks, don't just say "fix it". Give the error and the result you expected, and ask for the cause first. Otherwise the AI might just hide the error.

```text
This part doesn't work: [feature name].
Error message: [paste the full error here]
What I did: [step by step]
What I expected: [what should have happened]
Don't change the code yet. First reproduce the error, find the root cause and explain it to me from the code.
Then make the smallest change that fixes the cause itself, without hiding the error.
Finally, add a test for this bug and run all the tests again.
```

## 6. Security

Hand the review to a fresh chat that did not write the code. Paste this prompt into a new chat.

```text
Someone else wrote this code. Read PRD.md and ARCHITECTURE.md, then review the project's code. Don't change anything yet.
Check these four things:
1. No key, password or token is left in the code or the Git history.
2. On every request, the backend checks that this user is allowed to see or change this data.
3. User input is validated in the backend too.
4. Every feature matches its rule in PRD.md.
For each problem, give me the file, the line number, how serious it is and a suggested fix.
```

> A key that has been in your code or Git once is no longer safe. Deleting it is not enough: create a new key and revoke the old one.
