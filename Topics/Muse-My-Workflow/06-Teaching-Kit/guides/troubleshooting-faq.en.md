# Muse Troubleshooting FAQ

Entries with source links draw on observations or guides from earlier modules. Entries without those links describe general teaching principles.

## Getting Started and Entering Information

### I keep mixing up Muse and Meta AI

At the start of a web exercise, check that the address is muse.ai. If the help page and the signed-in app differ, record the device, date, and menu. Describe only actions available on the screen you checked. [M3 reproduction steps](../../03-VibeLearn-on-Muse/guides/muse-vibelearn-test.en.md) · [M1 connection rules](../../01-Workflow-Fit-Map/guides/do-not-upload.en.md)

### When Muse says “I'll remember that,” has it been saved?

Ask Muse to describe what was saved and where to find the file or memory. Then check in a new conversation whether it applies. [M3 reproduction steps](../../03-VibeLearn-on-Muse/guides/muse-vibelearn-test.en.md)

### What should I check before using or disconnecting a connector?

Treat everything in the connector's scope as material you are providing to Muse. In actual use, respect your approval settings under Settings → Permissions → Connectors. Check the scope of disconnecting a service separately from the scope of asking Muse to forget stored memories. [M1 connection rules](../../01-Workflow-Fit-Map/guides/do-not-upload.en.md)

### What may I enter into Muse?

Check the sensitivity of the material and the purpose of the task first. Use public material or fictional examples. If you need to mention another person, keep only their name and relationship. Leave out contact details, amounts, and internal decisions. [M1 naming rules](../../01-Workflow-Fit-Map/guides/do-not-upload.en.md)

### The answer is too broad

Tell Muse what result you want, who it is for, how long it should be, what materials to use, and what to leave out. Turn unclear items in the result into separate questions to verify.

### Muse transcribed my voice incorrectly

Check and correct important details such as names, dates, amounts, and locations yourself. Mark words you cannot verify as unconfirmed and keep guesses out of the record.

### Muse states facts without sources

Add “Tell me when the file does not contain that information” to the request. Open the returned file and check for forecasts, dates, or numbers missing from the original. [October 25 M2 teaching notes](../../vl_worklog/20261025_M2_Muse-My-Workflow.md#-가르칠-때) · [M3 reproduction steps](../../03-VibeLearn-on-Muse/guides/muse-vibelearn-test.en.md)

### The edited text no longer sounds like me

Specify whether you want spelling corrections, rewrites, a summary, or page layout. To retain your wording and tone, say, “Keep the content and wording and fix only the spelling. Ask me before you cut anything or add a sentence.” Compare the versions before and after. When a long text needs a different layout, check whether any content was removed. [Block 2 editing exercise](lesson-cards.en.md#request-an-edit-that-preserves-the-source)

## Choosing What to Delegate

### Should I delegate a task if Muse can do it?

Decide whether delegating is worthwhile by considering material sensitivity, personal context needed, the benefit of using Muse from your current location, and how much editing the output will require. [M1 workflow fit assessment](../../01-Workflow-Fit-Map/guides/workflow-fit-map.en.md)

### Can Muse send an email or publish a post for me?

In class, stop at the draft. A person checks the recipient, facts, and tone and decides whether to send or publish.

### I need internal documents and public information for the same task

Keep internal documents out of classroom practice. Reframe the question around public information if possible. Use an approved local environment when internal context is essential.

## Files and Retrieval

### I cannot find the file Muse made

Ask Muse to confirm the file name, save location, and whether creation completed. Download and open the individual file from Library. In the November 29, 2026 web interface, Library's “Spaces ▾” menu listed Files (Spaces and Documents), Media (Images, Videos, and Podcasts), and System files. Look in Documents for documents and in Spaces for interfaces and tools Muse made. Settings → Data controls → Download your agent data downloads a complete ZIP. [New feature exercise](../../05-Daily-Use-Guide/guides/new-features-practice.en.md#exercise-1--explore-the-four-tabs-10-minutes) · [M2 retrieval comparison](../../02-Muse-to-Vault/guides/transfer-comparison.en.md)

### The Markdown formatting or links changed

State the required frontmatter keys and file conventions explicitly in the handoff materials. Open the returned file and compare its keys, links, and headings with the original. [M2 cleanup instructions](../../02-Muse-to-Vault/guides/vault-cleanup-prompt.en.md)

### A file is in Dropbox, but Muse cannot find it

Give Muse the exact folder and file path and ask it to open that file directly. If it fails, record the query, search scope, and error. Check for differences in search behavior across cloud services before drawing a conclusion about the cause.

### Will the result come back even if the PC is off?

Expect this only with a sync folder you have verified. Complete three steps yourself: create the file in Muse, restart the PC, and check the local file path and contents.

### Can I put the result directly into the Vault?

Check the retrieved file's contents and sources first. Review for duplicates, personal information, frontmatter, and links, then have a person file it in its final location.

## Connecting and Searching Materials

### Does Muse automatically search all of Dropbox?

Give it an exact path or tell it to use an index to find the relevant files. Then check the list of files it actually read before assuming your search was comprehensive.

### Can I skip checking original files when I have an index?

An index is a table of contents for locating candidate files. Open the source and check the facts and dates against it when preparing an answer.

### Does Muse follow links in connected notes?

In one exercise with synthetic materials, Muse followed a link that included a path. It may be unable to check the source if the target lies outside its access scope. Check which file it read, its path, and the source date. Check freshness separately from whether the link opened. [Scope verified in M4](../../04-Vault-Connection/README.en.md)

### Will uploading more material make search more accurate?

Amount alone provides no guarantee of accuracy. Use a small test collection to check which files Muse found or missed and whether the evidence matches the answer.

### May I include personal information?

Decide whether it is essential to the purpose and connection scope, then verify that the tool and folder are approved. Use fictional information in teaching examples.

### The document I just edited does not appear on GitHub

Verify the path and commit on the remote to make sure the correct branch was pushed. Local edits and commits remain local until pushed. [What the topic initially missed](../../README.en.md)

## New Screens and Chrome Extension (Added November 29, 2026)

### I asked Muse to keep track of something, but it never notified me

A goal in Goals records progress and does not run on its own. For checks or notifications at specific times, request a separate scheduled task, such as “Check X every morning and let me know what you find.” You will need to share information from sources Muse cannot access, such as KakaoTalk or a conversation you heard in person. New Feed posts do not generate push notifications. In one beginner lesson, Muse did not send an event reminder, so we used the calendar app for reminders in that setup. [New feature exercise 2 results](../../05-Daily-Use-Guide/guides/new-features-practice.en.md#exercise-2-results-claude-in-park-changsoos-chrome-during-live-38-on-nov-29)

### The Chrome extension cannot read the page I am looking at

First select **Let Muse control this tab** above the input field in the side panel. Until you do, Muse cannot see the tab and may make an inference from other material if you say “the page on the left.” Granting control produces a “debugging this browser” notice and a Muse tab group. Check that the answer contains a detail unique to that page, such as its title or first item. Choose Cancel when finished. Keep the extension away from banking and internal material tabs. [New feature exercise 3 results](../../05-Daily-Use-Guide/guides/new-features-practice.en.md#exercise-3-results-live-38-on-nov-29)

### How can I get Muse to follow a rule every time?

State the rule clearly once. For example, say, “Save results in dated folders under X in Dropbox.” Then check that it appears as an entry under **Identity → MEMORY** in the right chat panel. The interface confirmed on November 30, 2026 that Muse reads its MEMORY file at the beginning of each conversation. It serves the same role as instructions for the AI at home. Put the same rule in your home Claude or Codex instruction files (AGENTS.md or CLAUDE.md) to use a consistent rule when working at home or away. Correct an inaccurate entry directly in MEMORY or ask Muse to forget it. [New feature practice](../../05-Daily-Use-Guide/guides/new-features-practice.en.md)

### Feed shows updates I do not want

Use Edit under YOUR FEED PROMPT at the top of Feed and describe what to include and exclude. Saving applies the changes to future posts. Muse reported on November 29 that it offered no off switch or frequency setting.

### Ideas cards pile up or disappear

Ideas cards are cleared after about two weeks or when the work is already complete. To remove one manually, press and hold the card and dismiss it. Muse reported on November 29 that it could not dismiss cards itself. Decide whether a suggestion fits your work before acting on it.

## Recovery and Next Steps

### I did not get the result I wanted

Record the question, inputs, files read, result, and where things went wrong. Change one element at a time and try again.

### When should I go back to a locally run AI tool?

Consider working locally when the task needs complex context from the original Vault, bulk changes, review of internal material, or exact preservation of links and metadata.
