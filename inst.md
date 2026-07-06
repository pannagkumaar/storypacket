ChallengeEvaluation

[Story Packet Evidence Trace Restoration](/quests/eris/problems/jx7fgas5q66tvetb65fvzzdww189vywh)
-------------------------------------------------------------------------------------------------

Sequence To SequencemediumAccepted

Higher score is better

Score range: 0 to 1

#### Problem Description

Overview

Each row contains a lossy story packet: a compressed narrative memory made from a title-free story summary, a few structural hints, and a probe asking about one event, motivation, relationship, or outcome. The original answer trace has been removed. Your task is to restore that trace as a compact JSON object with two parts:

* `answer`: the short phrase that resolves the probe.
* `support_phrase`: the focused phrase from the packet that shows why the answer is justified.

This is not an answer-only reading task over full original narratives. The packet is deliberately compressed and anonymized, and the target is a paired answer-and-evidence trace. Strong submissions must identify the specific narrative moment being queried, avoid nearby distractor events, and return a support phrase that is narrow enough to audit the answer.

Dataset

The prepared challenge files contain 2,592 labeled training rows and 1,008 evaluation rows. The split is grouped by underlying story before anonymization, so evaluation story packets are not reused in training.

Files:

* `train.csv`: Labeled examples with public input fields and `answer_json`.
* `test.csv`: Evaluation examples with the same public input fields but without answers.
* `sample_submission.csv`: A valid low-information submission with all evaluation ids.

Columns:

* `id` (`string`): Opaque task id.
* `story_uid` (`string`): Anonymized story grouping key.
* `context_bundle` (`string`): Story packet containing compressed narrative context, structural hints, and task framing.
* `question` (`string`): Probe to resolve from the story packet.
* `answer_json` (`JSON object string`, train only): Reference answer trace.

The expected answer object has exactly:

* `answer` (`string`): Brief answer phrase, at most 260 characters.
* `support_phrase` (`string`): Focused support phrase, at most 700 characters.

Submission Format

Submit a CSV with exactly these columns, in any order:

* `id`
* `answer_json`

Each `answer_json` value must be a JSON object with exactly `answer` and `support_phrase`. Both fields must be non-empty strings. Extra keys, malformed JSON, duplicate ids, missing ids, extra ids, extra columns, and values outside the field limits are rejected before scoring.

Example submission:

```
id,answer_json  
nqa_lcar_0026ef96823e,"{""answer"":""by disabling the device mechanism"",""support_phrase"":""locates the cobalt bombs and disables the transmission mechanism""}"  
nqa_lcar_0051f359f000,"{""answer"":""the missing family member"",""support_phrase"":""the family searches for the missing relative""}"  
nqa_lcar_00701c2b38b3,"{""answer"":""because the plan failed"",""support_phrase"":""the plan fails and the group changes course""}"
```

Evaluation

Scores are bounded from `0` to `1`, with higher better.

For each row:

`row_score = 0.70 * answer_token_f1 + 0.30 * support_phrase_token_f1`

Definitions:

* `answer_token_f1` is standard token F1 between submitted `answer` and the reference answer.
* `support_phrase_token_f1` is standard token F1 between submitted `support_phrase` and the reference support phrase.
* For each F1 term, precision is overlapping token count divided by submitted token count, recall is overlapping token count divided by reference token count, and F1 is `2 * precision * recall / (precision + recall)`.

The final leaderboard score is the arithmetic mean of row scores across all evaluation rows. A perfect private-answer submission scores exactly `1.0`.

What Not To Use

* Hardcoded mappings from task ids to answers.
* Lookup of original narratives, story titles, hidden grouping ids, or exact upstream examples.
* Non-public files, answer files, row order, or package-generation internals.
* External copies of the exact generated evaluation rows.

Expected Output

Output to `./working/submission.csv`