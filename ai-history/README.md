# AI History

This folder documents how AI was used to produce [`../design.md`](../design.md) for the "10 Billion Accounts" system design assignment.

## Contents

| File | What it is |
|---|---|
| `README.md` | This overview: tool used, how AI was used, prompt index, corrections |
| [`prompts-log.md`](./prompts-log.md) | **All 27 prompts I sent, verbatim**, each with a factual summary of the AI's answer |
| [`transcripts/`](./transcripts/) | The **full raw chat export** (primary source) |

**Suggested reading order:** this README, then `prompts-log.md`, then the transcripts for the full answers.

## Tool used

Claude (Anthropic) through the claude.ai chat interface. All 27 prompts were sent in a single conversation.

## About the summaries (please read)

The prompts in `prompts-log.md` are copied exactly as I sent them. The only edit is that a recruiter's name and profile links in the first prompt are replaced with `[REDACTED]`, because the repository is public.

The short summaries of the AI's answers were **written by the AI itself** at my request. They describe what each answer contained, and are not a substitute for the transcripts, which show the complete answers.

## How I used AI

| Phase | Prompts | What happened |
|---|---|---|
| A. Understanding the problem | P01 to P10 | I asked for the problem to be explained step by step in Hinglish. The AI gave small exercises, and I answered two of them in my own words (P06, P08). |
| B. Staged design discussion | P11 to P21 | One topic per prompt: problem and challenges, requirements, architecture, database comparison, race conditions, Redis, sharding, REST API, diagrams. |
| C. Consolidation | P22, P23 | The decisions were combined into `design.md`, first freely, then against a fixed 25-section list. |
| D. Packaging | P24, P26 | Folder and zip of the repository. |
| E. Critical review | P25 | Five specific weak areas of the design were reviewed and fixed (idempotency fingerprint, recovery with separate databases, DynamoDB assumptions, email normalization, this AI history). |
| F. Documentation | P27 | This AI history. |

## Prompt index

| # | Topic | `design.md` sections |
|---|---|---|
| P01 | Assignment brief and choice of problem | context |

| P02| How to start (act as a senior engineer) | process |

| P03 | Full assignment prompt (pasted document) | scope |
| P04 | Explain the problem and challenges, no solution | 
| P05 | Hinglish version  | 
| P06 | Functional and non-functional requirements, assumptions | 
| P07 | High-level architecture | 
| P08 | Database comparison and recommendation |
| P09 | Race conditions, unique constraints, atomic operations, transactions | 
| P10 | Redis: caching, invalidation, why not the source of truth | 
| P11 | Sharding, partitioning, consistent hashing, scaling | 
| P12 | REST APIs in Node.js and Express | 
| P13 | Mermaid architecture diagrams | 
| P14| Combine everything into `design.md` | all |
| P15| Regenerate `design.md` against a 25-section list | all |
| P16 | Review and improve five areas | 

| P17 | AI history | this folder |

## Problems found in AI output, and how they were resolved

| # | Where | What the AI first said | What was wrong | Resolution |
|---|---|---|---|---|
| 1 | P01 vs P14 | Raw data size ~500 GB (10 billion keys at ~50 B) | Each account has two keys (username and email): 20 billion keys, about 1 TB raw | Later answers and `design.md` Section 5 use 20 billion keys |
| 2 | P03 vs P14 | Example of ~100 million signups per year | Only an illustration; P14 used 500 million per year | Section 5 states 500 million per year as an explicit assumption to validate |
| 3 | P20 | Idempotency lock takeover did not compare the payload fingerprint | A different payload could take over an expired lock | Fixed in `design.md` Section 14.4 (fingerprint checked first; takeover is a compare-and-swap) |
| 4 | P20, P22 | Fingerprint was a plain SHA-256 of username and email | Guessable, and did not cover the password | Replaced by HMAC-SHA-256 with key ids; raw password never stored (Section 14.4) |
| 5 | P21, P22 | Reconciler checks "no account exists", then deletes the claims | Racy: the account can appear after the check. The statement that a slow signup would then "fail with an error" was not true of that design | Replaced by a `PENDING` to `ACTIVE` claim lifecycle where the reconciler's abort and the signup's commit conflict on the same items (Section 20.4) |
| 6 | P20, P22 | Email normalization via `split("@")`, stripping dots and `+tag` for Gmail | Weak parsing, no internationalized-domain handling, and Google-hosted custom domains are not covered by the Gmail rule | Conservative eight-rule policy with a Gmail-only allowlist (Section 12.3) |

Rows 3 to 6 were found during the review requested in P25.

## Limits stated in the design itself

`design.md` is explicit that its numbers are assumptions, that the code sketches have not been executed, and that provider-specific claims are marked **[VERIFY]** and listed in its Section 25.4. See Sections 5 and 25 of the design.
