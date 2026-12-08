# Interview protocol

Ask one question per turn, then end the turn and wait for the answer. The next
question comes from that answer: follow up on it — why, an example, the last time
it happened, how the other role finds out — until it is concrete enough to write
down or becomes an open question. Only then move to the next topic. Never send a
batch of questions.

The interview must cover the ground below, in this order, before it ends. When
a stretch closes, return something to the user (a summary, a finding, a draft
section) together with the next question.

## Asking

- **Known options** (most of *Shape*): the format of
  `../../../references/grilling.md` § Questions — titled, options as a list
  with a one-line consequence each, and a recommended answer that "yes" accepts.
  Use the runtime's interactive question tool when it has one; otherwise ask in
  chat and end the turn.
- **Open questions** (*Pitch*, *Detail*, every follow-up): in chat, as prose,
  without options.

## Pitch — the first question

Ask for the idea in free prose, anchored on:

- the problem and who feels it today
- how they solve it now (spreadsheet, chat group, another product, nothing)
- why this person, why now
- what must be true in three months to call it a success

Do not turn this into a form. Missing parts are recovered with follow-ups.

## Competitor (no question)

If a competitor is named or obvious, read its site, pricing, and app-store
listing. Report in 3–5 lines what it offers and where the gap is: feature,
experience, or business model. Never ask the user to describe what you can read.

## Shape (multiple choice)

One question per intent. Adapt wording to the domain; keep the intent:

| Intent | Why it matters |
|---|---|
| Who pays and who decides | Defines the product and the sales motion |
| First customer segment | Prevents building for everyone |
| Real pilot available | No pilot is a risk to record |
| Must-have notification channel | Push implies an installable app; constrains the technical design |

## Detail (open questions)

Frame it once: "answer as if I were a partner who doesn't know the context."
One topic at a time, with follow-ups:

1. What concretely fails in what they use today? Ask for the last month, and
   ask about the other roles (operator, buyer), not only the user's own.
2. The primary user's day as a flow of information: what happens, who records
   it, how and when the other side finds out, what they do with it. → stories.
3. What will they not do in v1 even if the competitor has it? → non-goals.
4. Constraints: expected price and reference point, devices, connectivity,
   who builds it, external deadlines.

## Proposals to correct

Never ask "how will you measure success?"; it rarely has an answer. Instead,
present in one message:

- 3–5 metrics derived from the stories, each with target and measurement,
  marked as proposed
- the drafted non-goals, for the user to strike or add to
- the 1–3 product decisions the draft made on their behalf

Ask for corrections, not approval. A reverted non-goal becomes a candidate story.
The interview ends when the user has confirmed the metrics and non-goals.

## Redirects

| Signal | Action |
|---|---|
| User describes the technical solution | Record it under `Technical notes`; return to the product question |
| User says "I don't know" | Open question with owner and date; name the third party if they own it |
| User wants everything in v1 | Remind them stories are candidates; `mvp` decides |
| More than 15 stories | Likely two products; ask which comes first |
