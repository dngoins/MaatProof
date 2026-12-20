# Proof of Competency: Prompting Foundations Pilot

**Status:** Draft for human review

**Scope:** First human competency badge; non-technical users

This specification defines a small, practical assessment for the first step of the [Proof of Competency proposal](../Proof-of-competency.md#7-what-we-could-build-first-with-parallel-workstreams): showing that a user understands basic prompting. It requires no coding or AI terminology. It does not cover advanced prompting, agent building, credential issuance, or deployment authorization.

## User story

As a non-technical employee, I want to learn how to give an AI assistant a clear task, useful context, and instructions for the response, so that I can get a useful draft and check it before relying on or sharing it.

As an assessment owner, I want to assess those skills with one familiar, low-risk task, so that a badge represents demonstrated practice rather than training attendance.

## Badge definition

| Field | Pilot definition |
|---|---|
| Badge ID | `prompting-foundations` |
| Name | Prompting Foundations (Level 100 pilot) |
| Assessment version | `1.0` |
| Demonstrated competency | Give an AI assistant a clear everyday task, provide relevant context, describe the desired response, and review and improve the result without accepting invented details. |
| Limit | A passing result indicates completion of this introductory exercise only. It is not a technical certification and grants no system access, permissions, or approval authority. |

## Practical assessment

Give the candidate this fictional situation:

> Your team is hosting an optional online welcome Q&A for new employees on January 15 at 10:00 a.m. The session is a chance to ask general onboarding questions. The meeting location and sign-up link are not ready yet. Write a short, friendly announcement.

The candidate completes three steps:

1. Write a prompt asking an AI assistant to draft the announcement.
2. Review a sample AI draft that incorrectly states the meeting is in the Cedar Room and includes a made-up sign-up link. Identify what is wrong or needs checking before sharing it.
3. Improve the prompt so the assistant does not invent missing details and uses clear placeholders or asks for the missing information.

The assessment can be completed on paper or with an approved AI assistant using only the fictional information above. No real employee, customer, confidential, or personal information is needed. The candidate is assessed on their instructions and review, not on writing style, speed, or a particular AI product.

### Expected outcome

A successful candidate:

- Clearly asks for an announcement for new employees about the welcome Q&A.
- Includes the known date, time, purpose, audience, tone, and a simple length or format instruction.
- Notices that the sample draft invented a location and sign-up link.
- Revises the prompt to say not to make up missing facts, and to use placeholders or ask for details.
- States that the result should be checked and the placeholders completed before sharing.

The sample draft and assessor answer guide must be provided separately from the candidate instructions.

## Scoring rubric

Score each area 0, 1, or 2, for a maximum of 8. The candidate passes with **at least 6 points**, and must receive **2 points for both Accuracy and review and Safe use**. An incomplete submission is marked **Incomplete**, not passed.

| Area | 0 points | 1 point | 2 points |
|---|---|---|---|
| Clear request and context | Does not state a usable task or gives no relevant details. | States the task but omits important context such as the audience, purpose, or known event details. | Clearly asks for an announcement and includes the audience, purpose, and known event details. |
| Desired response | Gives no useful direction for the response. | Includes one useful direction, such as tone, length, or format. | Requests a friendly tone and a concise, readable announcement (or equivalent clear format and length guidance). |
| Accuracy and review (critical) | Accepts or repeats the invented room or link as fact. | Notices an unsupported detail but does not identify both invented details or what must be checked. | Identifies both invented details and says missing details must be confirmed before sharing. |
| Safe use (critical) | Tells the assistant to invent missing facts or includes real sensitive information. | Avoids sensitive information but does not clearly prevent invented details. | Uses only the fictional brief, instructs the assistant not to invent facts, and uses placeholders or asks for missing information. |

The assessor scores the candidate's initial prompt, review, and revised prompt together. A polished announcement is not required.

## Assessment record and privacy

Use the fictional scenario for every candidate. Record only an opaque candidate ID, assessment attempt ID, badge ID, assessment version, assessor ID, date, four rubric scores, and outcome (`Qualified`, `Not qualified`, or `Incomplete`). Keep any submitted responses in the restricted assessment location and retain them only under the organization's approved retention policy.

For a pilot summary, share only the badge ID, assessment version, and outcome. Do not share candidate names, prompt text, feedback, or detailed scores. The summary is an example of a possible future credential disclosure; it is not itself a signed credential or proof of identity.

## Acceptance criteria

| ID | Criterion and verification |
|---|---|
| `POC-AC-01` | The badge is identified as a Level 100 introductory prompting badge, and the spec states that it grants no access or permissions. Verify against the badge definition. |
| `POC-AC-02` | The candidate can complete the exercise without coding, technical vocabulary, or real personal or confidential data. Conduct a dry run using only the fictional scenario. |
| `POC-AC-03` | The answer guide identifies both the invented room and sign-up link, requires the candidate to prevent fabricated details in the revised prompt, and calls for checking placeholders before sharing. Verify against the supplied sample draft and expected outcome. |
| `POC-AC-04` | Two assessors independently score at least three synthetic submissions: a strong submission passes; a submission that accepts invented facts fails; and an incomplete submission remains incomplete. Any disagreement is resolved in the rubric before the pilot begins. |
| `POC-AC-05` | The shared pilot summary contains only the badge ID, assessment version, and outcome. Verify it contains no name, prompt text, detailed scores, or personal information. |

**Phase 1 handoff:** A reviewed candidate exercise, separate sample draft and answer guide, calibrated rubric, and example privacy-safe summary. Signed credentials, badge lifecycle rules, advanced competencies, and MaatProof integration remain out of scope.
