# Finance Practice Desk

**[Download v2.1.0 (ZIP)](https://github.com/hiimpharaoh/finance-practice-desk/releases/download/v2.1.0/Finance-Practice-Desk-v2.1.0-study.zip)** · [Quick start](#quick-start) · [Worked example](#worked-example) · [Version history](#version-history)

An offline study tool for Levels I and II of the 2027 CFA® Program. When you miss a question, open the lesson from your answer, check the formula and change an input to see where the calculation went wrong.

Practice, timed mocks and 317 English lessons with optional Chinese guides run in one HTML file. The project is independent of CFA Institute and free for [personal, noncommercial study](LICENSE.md).

![Level I practice screen with mixed practice, the study index and the offline textbook](docs/images/practice.webp)

## Quick start

1. Extract the ZIP to a folder you plan to keep. If you are upgrading, [back up your progress](#progress-and-privacy) first and keep the old file in a separate folder.
2. Open **Finance-Practice-Desk.html** in a regular Chrome or Edge window on your computer. No installation, account or server is required.
3. Choose **Level I** or **Level II**. Start a practice session or open **Textbook** and search in English or Chinese. Only links to online references need an internet connection.

**Already on v2.1.0?** Keep your current file and progress. Both v2.1.0 downloads contain the same app. Only the README and license differ.

## Worked example

**Why is 17.76% the wrong answer?** Suppose the three-year spot rate is 6% and the five-year spot rate is 7%, both compounded annually. What annual forward rate do they imply for years four and five?

If you choose 17.76%, select **Read lesson** after submitting your answer. The lesson shows which part of the calculation you got right.

![The lesson identifies 17.76% as the total return over two years](docs/images/review.webp)

Divide the five-year growth factor by the three-year growth factor to isolate the final two years.

| Calculation | Result |
| --- | ---: |
| Growth factor over years four and five | 1.07⁵ ÷ 1.06³ ≈ 1.177609 |
| Total gain over both years | 1.177609 − 1 ≈ **17.76%** |
| Annual forward rate | √1.177609 − 1 ≈ **8.52%** |

To try it without answering a question, go to **Level I → Textbook**, search for **Isolating a forward rate** and open **Try it yourself**.

![Interactive example showing the five-year rate slider, growth factor, two-year gain and annual forward rate](docs/images/forward-rate.webp)

Move the five-year spot rate down to **6%**. Both spot rates now match. The annual forward rate falls to **6.00%**, while two years of compounding produce a **12.36%** gain.

## Practice and review

| | Level I | Level II |
| --- | --- | --- |
| Exercises | 12,231 standalone questions | 493 cases with 1,972 questions |
| Study index | 340 checkpoints | 382 checkpoints |
| Format | Three answer choices | Four three-choice questions per case |
| Timed mock | Two 135-minute sessions of 90 questions | Two 132-minute sessions of 11 cases |
| Mock score | 160 scored questions, 20 trial questions | 20 scored cases, 2 trial cases |
| Review | Reasoning, common mistakes, pacing and selected calculator steps | Case exhibits, answers, worked explanations and case times |

The exercise counts include variations on the same methods. Level II covers 155 case types. All exercises are simulations. Each question links to a lesson, including individual questions within a case.

<details>
<summary>Lessons, formulas and the review list</summary>

The textbook covers ten topics. Use **Formula sheet** to check variables and assumptions, or **Decision rule** to work through a judgment call. In 247 interactive examples you can change an input and see the result. Each chapter includes two unscored checks, one with different conditions. Reading and all 634 checks leave practice scores unchanged.

**Textbook → Revisit** groups missed questions by chapter. It uses the latest submission for each question, including blanks and Level I guesses. A correct retry clears that question from the list. Level I tracks skills separately for spaced practice, so the same skill may come up again.

Use **Save** to bookmark a chapter and **Mark as read** to track reading in the current level. You can retry the original question or practice another exercise when one is available.

</details>

<details>
<summary>Scoring, retests and timed mock rules</summary>

**Level I.** Click an answer or press A, B or C. The practice tracker treats guesses as misses and schedules retests after three other practice attempts. Skips count toward that interval. Mock questions do not. See **Readiness criteria** for the training targets that unlock mocks. Mock answers use ascending values for numerical choices and generally show shorter text choices first. Routine drills vary the order to discourage memorizing answer positions. The separate training score treats guesses as misses across the entire paper. The mock score counts correct selections, including guesses, only on scored items.

**Level II.** Read the case and submit four answers together. A case counts as complete when all four questions are answered in the same submission. Blanks count as misses. The timed mock is available immediately. You can flag cases, change selections and move between cases within the current session. The countdown continues if you switch levels or close the file. Both levels allow a break before you start session two.

In the level with an active mock, the textbook and previous solutions for questions or cases on that paper stay hidden until both sessions are submitted, including during the break.

The study index is an independent checklist. A check means you selected an answer for that question and submitted the exercise. Blank answers stay unchecked. A single example does not establish mastery of every application of a learning objective. Consult the current [Level I](https://www.cfainstitute.org/programs/cfa-program/candidate-resources/level-i-exam) and [Level II](https://www.cfainstitute.org/programs/cfa-program/candidate-resources/level-ii-exam) exam information for the official requirements. This app does not complete the required Practical Skills Module or predict a passing score.

</details>

## Progress and privacy

Progress stays in your current browser profile, with a separate record for each level. The app does not send answers to the project owner or sync them across devices. Use separate browser profiles on a shared computer.

Before moving, renaming or replacing the HTML file, switching devices or clearing browser data, open **Progress & settings → Export progress** once in each level that you use. Keep the JSON files private. To resume elsewhere, select the matching level and use **Import progress**. Restoring replaces only that level’s record.

<details>
<summary>Restoring backups from earlier versions</summary>

Both levels accept their own v2.0.0, v2.0.1, v2.0.2 and v2.0.3 backups. The v2.1.0 backups include your saved chapters and reading marks. Earlier Level I v4 backups can also be imported. Saved scores are preserved, but review may show revised scenarios or answer text for older attempts. Historical mocks without trial designations retain their original 180-question basis.

</details>

## Version history

**[v2.1.0](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.1.0)** added the offline textbook, feedback for each incorrect choice and interactive examples. The question bank and scoring are unchanged from v2.0.3.

**[v2.0.3](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.0.3)** revised 22 questions. For example, a Level II case now shows actual values alongside both forecasts so learners can check the forecast errors. Question IDs and correct answer positions stayed the same.

<details>
<summary>All versions, downloads and instructions for switching versions</summary>

| Version | Scope | Availability |
| --- | --- | --- |
| [2.1.0](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.1.0) | Added the offline textbook, choice-specific explanations, formulas, interactive examples, knowledge checks and a review list by chapter | [Current ZIP](https://github.com/hiimpharaoh/finance-practice-desk/releases/download/v2.1.0/Finance-Practice-Desk-v2.1.0-study.zip) · [Original ZIP](https://github.com/hiimpharaoh/finance-practice-desk/releases/download/v2.1.0/Finance-Practice-Desk-v2.1.0.zip) |
| [2.0.3](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.0.3) | Revised 22 questions to resolve conflicting forecast data, clarify assumptions and improve explanations and wording | [Download ZIP](https://github.com/hiimpharaoh/finance-practice-desk/releases/download/v2.0.3/Finance-Practice-Desk-v2.0.3.zip) |
| [2.0.2](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.0.2) | Fixed mock generation, review during timed sessions, countdown display and progress recovery | [Download ZIP](https://github.com/hiimpharaoh/finance-practice-desk/releases/download/v2.0.2/Finance-Practice-Desk-v2.0.2.zip) |
| [2.0.1](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.0.1) | Clarified questions and explanations, corrected mock breakdowns, retest timing and completion counts | [Download ZIP](https://github.com/hiimpharaoh/finance-practice-desk/releases/download/v2.0.1/Finance-Practice-Desk-v2.0.1.zip) |
| [2.0.0](https://github.com/hiimpharaoh/finance-practice-desk/releases/tag/v2.0.0) | 2027 practice for Levels I and II, study index, mock scoring and revised explanations | Public download |
| 1.0.0 | Earlier Level I practice and its original exercise bank | Private archive for the owner |

To return to a public version, open [Releases](https://github.com/hiimpharaoh/finance-practice-desk/releases), select the version and download the ZIP linked in its release notes. For v2.0.0, choose **Source code (zip)**. Extract to a separate folder. Keep the earlier file and export a progress backup before switching. Older versions may not recognize new questions, so keep a separate backup for each version. Version numbers refer to the app. The v4 label on an older progress backup describes its file format.

![Total downloads across releases](https://img.shields.io/github/downloads/hiimpharaoh/finance-practice-desk/total?label=Total%20downloads&color=64748b)

</details>

## Sharing and sources

Share [this project page](https://github.com/hiimpharaoh/finance-practice-desk) with classmates so each person can download a copy. Discuss the reasoning in your own words and keep backups private. The [personal study license](LICENSE.md) does not authorize reposting files, hosting a copy, redistributing the question bank or selling access.

The lessons and exercises use fictional scenarios and financial formulas. AI tools assisted with drafting, research and checks, including batch checks of public reference links. Practice questions are simulations. Scores are for self-assessment and cannot predict exam results. The materials may contain errors or omissions and provide no investment advice.

<details>
<summary>Official curriculum links and rights notices</summary>

For official material, consult the [2027 Level I topic outline](https://www.cfainstitute.org/sites/default/files/2027levelitopicoutline_online.pdf), [2027 Level II topic outline](https://www.cfainstitute.org/sites/default/files/docs/programs/cfa-program/2027-cfa_l2_topic_outline.pdf) and [Learning Ecosystem](https://www.cfainstitute.org/programs/cfa-program/learning-ecosystem). Some chapters link to earlier public overviews for background. Check important conclusions against your current curriculum. Use your own authorized account when required. Each external site has its own terms. A link gives no permission to copy or redistribute its contents.

The [license](LICENSE.md) applies only to rights held by the contributors. It preserves statutory exceptions and rights granted through GitHub, including viewing and forking. Keep the notices with your copy. For other uses, obtain any necessary permission from the relevant rights holders.

</details>

CFA® and Chartered Financial Analyst® are registered trademarks owned by CFA Institute. CFA Institute does not sponsor, endorse, review or warrant this tool. Other marks belong to their respective owners.

## Report a problem

For an error or a rights concern, [open a GitHub issue](https://github.com/hiimpharaoh/finance-practice-desk/issues/new). Give the app version, level, topic and chapter or case title. Describe the concern in your own words. A public source link can help locate the material.

**Issues are public.** Leave out real or recalled exam questions, details of what an exam tested, restricted study materials, screenshots of protected content, credentials, personal information and progress files. Follow your exam confidentiality obligations. For a formal copyright or trademark report, use [GitHub’s reporting channels](https://docs.github.com/en/site-policy/content-removal-policies/submitting-content-removal-requests) directly.
