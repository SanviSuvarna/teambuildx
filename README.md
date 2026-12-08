# BriefReady

**Turn a vague project request into a clear, editable brief. Nothing is guessed.**

Built by team **ByteX** for **CodeAstra India 2026, Round 2 (The Build)**.

**Live demo:** https://claude.ai/artifact/3TwHv6EVJThPFeLhFmm4zQ
(No sign-in needed. Use "Continue as guest" on the first screen.)

---

## The problem

Freelancers and small teams often receive project requests by chat or email, such as *"Build a modern website quickly."* These leave out the pages, features, content, deadline and definition of done. If the builder guesses, the client and builder expect different results.

## What BriefReady does

Paste one project request and BriefReady shows:

- **Confirmed**: details the client actually stated, with the exact phrase quoted.
- **Unclear**: vague wording such as "modern", "simple" or "ASAP", with a short reason why it is unclear.
- **Missing**: important decisions the request never settles (pages, deadline, budget, content owner, definition of done and more).

It then produces three editable outputs:

1. **Draft brief** built only from confirmed details. Anything unresolved reads **To be confirmed**.
2. **Deliverables checklist.**
3. **Questions for the client**, grouped by priority (must answer first, important, nice to know), ready to copy and send.

## How to use it

1. Open the live demo and choose **Continue as guest** (or sign in with the demo form).
2. Paste a client request, or press **Try an example**.
3. Press **Review request**.
4. Read the highlighted original wording and the labelled findings. Change any label if you disagree.
5. Edit the brief, checklist and questions in place, then press **Copy**.

## Completed features (Round 2)

- Paste input with the original wording shown beside the review, with confirmed and unclear phrases highlighted
- Extraction of deliverables, pages, features, deadlines, budget, platform, design references, hosting, audience, and stated responsibilities
- Confirmed / Unclear / Missing labels with quoted evidence
- Vague-term detection with a reason and a follow-up question for each term
- **Quote validator:** every Confirmed or Unclear item must match the original text word for word, otherwise it is downgraded to Missing
- User-changeable labels, with the brief, checklist and questions updating to match
- Editable brief, checklist and client questions, each with a Copy button
- Three built-in sample requests
- Demo sign-in screen with a guest option
- Light and dark appearance, keyboard-friendly controls and labels that never rely on colour alone

## Technology and implementation

| Part | Detail |
|---|---|
| App | One self-contained file: HTML, CSS and vanilla JavaScript (`briefready.html`) |
| Analysis | Rule-based engine: regular expressions for dates, counts, budgets, features and responsibilities, plus a dictionary of vague terms |
| Brief generator | Fixed templates, so it can only repeat what the client wrote and cannot invent facts |
| Validator | Checks each quote against the original text and downgrades anything that cannot be verified |
| Fonts | Atkinson Hyperlegible (Google Fonts) |
| Hosting | Published page |

**Privacy:** the analysis runs entirely in the browser. The pasted request is not sent anywhere and is not stored. The demo sign-in saves only a name and email in the browser's local storage. There is no server and the password is never stored.

## Changes from the Round 1 plan

| Plan | Round 2 build | Reason |
|---|---|---|
| React, TypeScript, Tailwind | Single HTML, CSS and JavaScript file | Fastest route to a working, openable product in the build window |
| Optional AI extraction layer | Not included yet | Rules-only first, so the core workflow is reliable; AI moves to Round 3 |
| Markdown download | Copy buttons only | Downloads do not work on the published page |
| No login in the plan | Demo sign-in with guest access | Added for a clearer first screen; guests are never blocked |

## Three improvements planned for Round 3

1. **AI-assisted extraction with the quote validator.** An optional AI step suggests extra requirements and vague phrases, and every suggestion must still pass the word-for-word quote check before it can be shown as Confirmed.
2. **"Client replied" mode.** Paste the client's answers and the tool closes the matching gaps, updates the brief and shows what is still open.
3. **Wider rule coverage and a regression test suite.** More request types (apps, branding, e-commerce), more phrasing patterns, and an automated test set of at least 15 sample requests.

## Known limitations

- Detection is rule-based, so unusual phrasing can be missed or mislabelled. Use the label controls to correct it.
- English only.
- The demo sign-in is not real authentication.
- The output is a draft. Review and edit it before sending to a client.



## AI and tools disclosure

AI assistance (Claude by Anthropic) was used to help plan the product and to write and revise the code and this documentation. The team reviewed and tested the result. No templates or other pre-existing code were used. Libraries: none; the only external resource is the Google Fonts stylesheet.

## Running locally

No installation is needed. Download `briefready.html` and open it in a browser.
