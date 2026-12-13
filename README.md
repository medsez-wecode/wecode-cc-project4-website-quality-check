# Website Quality Check

> WeCode Coding Club Project 4 · Testing and accessibility

**Status: idea.** The team has not started yet. This page explains the idea. We will decide the details together.

## The idea

We test a real website like professional testers: [wecodeplatform.com](https://wecodeplatform.com/), the website of WeCode. It has three languages (English, Finnish and Turkish), an events page and three forms.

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
- We agree on the test plan with the WeCode team before we start.

## The plan: 4 sessions

Each session is about 2 hours.

| Session | Goal |
|---|---|
| 1 | Write a test plan, then explore the site in 3 languages, on a phone and with a keyboard |
| 2 | Check accessibility (Lighthouse, axe, screen reader), try the form edge cases and write bug reports |
| 3 | Write automated tests with Playwright: pages in 3 languages, filters and form checks |
| 4 | Sort the findings by importance and present them to the WeCode team |

## What you will learn

- **Code:** test design, test automation with Playwright, accessibility (WCAG)
- **Beyond code:** writing a bug report that anyone can follow, giving feedback in a kind way, presenting to a real "client"

Why accessibility? Since June 2025, many digital services in the EU must be accessible by law (European Accessibility Act). It is a useful skill to have.

## Tools

Chrome (with Lighthouse), axe, a screen reader (VoiceOver on Mac, NVDA on Windows) and Playwright. Everything is free.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): one milestone per session, small issues and one pull request per issue. We will add these when the project starts.
