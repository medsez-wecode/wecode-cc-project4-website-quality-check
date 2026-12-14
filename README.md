# Website Quality Check

> WeCode Coding Club Project 4 · Testing and accessibility

## The idea

We test a real website like a professional test team: [wecodeplatform.com](https://wecodeplatform.com/), the website of WeCode. It has three languages (English, Finnish and Turkish), an events page and three forms.

We look for problems, write clear bug reports, automate the most important checks and present our results to the WeCode team.

## What we will test

- **Languages:** Is every page translated? Does the language switch open the same page in the other language? Are dates shown correctly?
- **Events:** Do the filters and dates work?
- **Forms** (membership, contact, newsletter): What happens with an empty field, a wrong email address, letters like ä, ö and ş, or a very long text?
- **Mobile:** Does everything work on a small screen?
- **Accessibility:** Can you use the site with only a keyboard, or with a screen reader?

## Rules

- We only open pages and click, like a normal visitor. No load tests and no attacks.
- The forms send data to WeCode's real system. We send test forms only if the WeCode team says yes. Otherwise we stop before the Send button.
- Our automated tests never press the Send button.
- We agree on the test plan with the WeCode team before we start.

## One test team, many areas

This is a team project. Every **area** has an **owner**: one person or a pair. Two shared jobs hold the team together: the test framework and the bug desk.

| Role | What the owner does |
|---|---|
| Languages | Every page in 3 languages, the language switch and the dates |
| Events | The filters, the dates, past and future events |
| Forms | The three forms: empty fields, wrong emails, ä, ö and ş, very long texts |
| Mobile | Small screens and touch |
| Accessibility | Keyboard only, screen reader, colour contrast, Lighthouse and axe |
| Test framework | Sets up Playwright, writes the shared helpers (for example "open this page in Finnish" or "fill in a form") and runs all tests on every pull request |
| Bug desk | Keeps the bug list clean: checks each report, joins duplicates, sorts by importance and prepares the final report |

A big team? Two people share an area. A small team? One person owns two areas.

### First we agree

Before testing, the team agrees on three things:

- **The test plan** (`docs/test-plan.md`): what we test, what we don't test, and the rules. The WeCode team approves it.
- **One bug report template:** steps, expected result, actual result, browser and device, screenshot.
- **One scale for importance:** Blocker, Major, Minor, Cosmetic.

### Nobody waits

Testing by hand starts on the first day. At the same time, the framework owner writes one simple automated test: open the home page in all three languages. When the shared helpers are ready, every area adds its own automated tests.

### We check each other

- **Two pairs of eyes.** A bug counts only when someone from another area can reproduce it from your report alone, without asking you. Remember the [Mystery Bug challenge](https://github.com/medsez-wecode/wecode-cc-challange-1)?
- **Shared helpers.** Every area writes its automated tests with the shared helpers. Need a new helper? Ask the framework owner in an issue instead of writing your own copy.
- **Sort together.** The bug desk leads one meeting where the whole team sorts all bugs by importance.

## Milestones

| Milestone | Done when |
|---|---|
| **M1 · Agree** | The WeCode team approved the test plan, the bug template and the scale are in the repository, every area has an owner, and the first automated test runs. |
| **M2 · Explore** | Every area explored the site and wrote bug reports. Someone else reproduced every report. |
| **M3 · Automate** | Every area has automated tests for its most important checks. They run on every pull request and once a week. |
| **M4 · Report** | The team presents the sorted findings to the WeCode team. |

## What you will learn

- **Code:** test design, test automation with Playwright, accessibility (WCAG)
- **Teamwork:** shared test helpers, checking each other's bug reports, sorting bugs together
- **Beyond code:** writing a bug report that anyone can follow, giving feedback in a kind way, presenting to a real "client"

Why accessibility? Since June 2025, many digital services in the EU must be accessible by law (European Accessibility Act). It is a useful skill to have.

## Tools

Chrome (with Lighthouse), axe, a screen reader (VoiceOver on Mac, NVDA on Windows) and Playwright. Everything is free.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): milestones, small issues and one pull request per issue. You can test and write tests at home or in the club. We meet to plan, sort the bugs, review each other's work and present. We will add the issues when the project starts.
