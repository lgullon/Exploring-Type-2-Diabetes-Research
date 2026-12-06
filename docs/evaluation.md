# Evaluation of the study ranking

Prepared by Architha Dhavala. Evaluation and automated checks run in Codespaces on December 3, 2026.

## What was evaluated?
I evaluated how changing the ranking priorities affects which studies will appear first. I compared our weighted ranking with a relevance-only keyword baseline using the same dataset and search rules. My goal through out all of this was to understand the tradeoffs between relevance, recency, and demographic reporting, rather than assuming that one ranking was automatically better. 

The evaluation used about 981 studies from the November 17, 2026 snapshot. I then ran the evaluation script in Codespaces and checked its results against the findings below. These comparisons describe how the ranking behaves but they do not establish that a higher-ranked study is scientifically stronger or more suitable for a patient.

## Process of evaluation:

The evaluation reuses the website’s existing search and ranking code. Both the baseline and weighted ranking search the title, summary, conditions, and interventions. 

For a nonempty query, a study is included if at least one search term matches the beginning of a word in those fields. However, capitalization and punctuation do not affect matching and with this, an empty search includes all findings. 

The query set and weight settings were specified in `scripts/evaluation/queries.json` before the first evaluation run. The queries cover different topics and a few specific checks, including an empty search, prefix matching, and a search with no results. They were not intended to represent every possible user search.

| Query | What it checks | Matching studies |
| --- | --- | ---: |
| Empty search | Browsing without search terms | 981 |
| metformin | A specific drug | 252 |
| exercise diet | Two lifestyle-related terms | 114 |
| cardiovascular kidney | Two complication-related terms | 109 |
| METFORMI! | Prefix matching, capitalization, and punctuation | 252 |
| bariatric | A topic with only five matching studies | 5 |
| zzzxqvnotatrial | A search with no matches | 0 |

Here, I compared three weighted settings with the relevance-only baseline.

| Setting | Relevance | Recency | Demographic reporting |
| --- | ---: | ---: | ---: |
| Relevance-only baseline | 100% | 0% | 0% |
| Default | 60% | 20% | 20% |
| Recency-heavy | 20% | 70% | 10% |
| Reporting-heavy | 20% | 10% | 70% |

All three components were available for this snapshot so none of these weights had to be disabled.

Each comparison used the same matching studies and ties were resolved by ascending NCT ID. For an empty query, the baseline was simply ID order because there were no search terms to score. 

### Measurements 

I compared the first five results, or all matching studies if fewer than five were available. In the script, this is `k = min(5, number of matches)`. 

- **Top-five overlap:** the number of study IDs shared by the weighted and baseline top-five lists, divided by k. An overlap of 0.60 means three of five studies appear in both lists. This measures membership, not their order.
- **Rank movement:** baseline rank minus weighted rank. A positive value means a study moved up.
- **Mean relevance:** the average fraction of distinct query terms matched by the top studies. For a two-term query, 1.00 means both terms matched and 0.50 means one matched.
- **Mean recency:** the average recency score, calculated against the fixed snapshot date using the existing ten-year scoring window. This is a score, not an average completion date.
- **Mean reporting:** the average fraction of four domains marked as reported: age, sex-or-gender, race, and ethnicity. This describes reporting presence, not participant diversity or study quality. Sex and gender remain separate in the displayed data.

Each study contributed equally to these averages. I did not pool participant counts or demographic percentages, or weight studies by enrollment. When there were no studies that matched, I set overlap and averages under unavailable rather than setting it to zero. 

## Results

The seven queries across three weighted settings produced 21 comparisons.

### Changes in the top-five studies

| Query | Default overlap | Recency-heavy overlap | Reporting-heavy overlap |
| --- | ---: | ---: | ---: |
| Empty search | 0.00 | 0.00 | 0.00 |
| metformin | 0.00 | 0.00 | 0.00 |
| exercise diet | 0.00 | 0.00 | 0.00 |
| cardiovascular kidney | 0.60 | 0.00 | 0.40 |
| METFORMI! | 0.00 | 0.00 | 0.00 |
| bariatric | 1.00 | 1.00 | 1.00 |
| zzzxqvnotatrial | Not available | Not available | Not available |

For several of the queries, none of the baseline top-five studies remained in the weighted top five. This shows that the priorities can substantially change the studies a user sees first.

However, zero overlap does not mean either list is incorrect since many studies had the same relevance score, especially for single-term searches. In those cases, ID-based tie breaking influenced the baseline order.

### Prioritizing recency changed term coverage

For **exercise diet**, the default setting kept studies matching both terms at the top. With recency-heavy weights, the top studies had higher recency scores, but some matched only one term.

| Setting | Mean relevance | Mean recency | Mean reporting |
| --- | ---: | ---: | ---: |
| Baseline | 1.000 | 0.000 | 0.700 |
| Default | 1.000 | 0.700 | 1.000 |
| Recency-heavy | 0.700 | 0.884 | 0.900 |
| Reporting-heavy | 1.000 | 0.700 | 1.000 |

Compared with the default setting, emphasizing recency raised mean recency from 0.700 to 0.884, while mean relevance fell from 1.000 to 0.700. Mean reporting also fell from 1.000 to 0.900.

This was a clear example of the tradeoff where a study can move up because it is more recent even if it covers fewer search terms. It also shows why users need to see the score explanation instead of interpreting the first result as the best study overall.

### Prioritizing reporting also changed the results

For **cardiovascular kidney**, reporting-heavy weights increased mean reporting compared with the baseline, with a small decrease in term coverage.

| Setting | Mean relevance | Mean recency | Mean reporting |
| --- | ---: | ---: | ---: |
| Baseline | 1.000 | 0.218 | 0.800 |
| Default | 1.000 | 0.381 | 0.950 |
| Recency-heavy | 0.500 | 0.878 | 0.900 |
| Reporting-heavy | 0.900 | 0.499 | 1.000 |

With reporting-heavy weights, mean reporting rose from 0.800 in the baseline to 1.000, while relevance fell from 1.000 to 0.900. With recency-heavy weights, every top-five study matched one of the two query terms, giving mean relevance 0.500. This follows the search rule, which requires at least one matching term rather than all terms.

A reporting score of 1.000 means that all four reporting domains were marked as reported. However, it does not directly establish that the study enrolled a diverse population or reported every participant’s information completely.

### Overlap did not capture every ranking change

The **bariatric** query returned only five studies. All five therefore appeared in every top-five list, giving overlap 1.00 even though their order changed.

| Study ID | Baseline rank | Rank in each weighted setting | Movement |
| --- | ---: | ---: | --- |
| NCT02762708 | 5 | 1 | Up 4 places |
| NCT00432809 | 1 | 2 | Down 1 place |
| NCT01073020 | 2 | 3 | Down 1 place |
| NCT01117311 | 3 | 4 | Down 1 place |
| NCT01213940 | 4 | 5 | Down 1 place |

This example showed why rank movement was useful alongside overlap. We can also see that keeping the same studies in the list does not mean users see them in the same order.

### Matching and no-result checks

**metformin** and **METFORMI!** returned the same 252 candidates and the same top-five IDs for each corresponding setting. This was consistent with the intended prefix, capitalization, and punctuation handling.

The unmatched query returned zero candidates under every setting. The evaluation reported unavailable overlap and averages instead of treating the empty result as a zero-quality ranking.

## Interpretation and limitations

The results show that the priorities affect both the membership and order of the first five results. They show why the explanations matter, it could be because a study may rank higher because it is more recent or reports more demographic domains, even when it matches fewer search terms. 

I cannot conclude that the weighted ranking is more accurate than keyword search. There were no independent relevance judgments or clinical quality labels. The queries were deliberately selected, and the weights and ten-year recency window were design choices.

Other limitations include:

- Relevance scores often tied, making the NCT-ID tie breaker important to the baseline order.
- Top-five overlap ignores order within the list and does not describe the remaining results.
- Matching words does not necessarily capture the meaning or usefulness of a study.
- Reporting presence does not establish scientific quality, balanced enrollment, or complete information about every participant.
- Missing demographic information does not show that a group was excluded.
- Different demographic categories and denominators cannot automatically be combined.
- This registry cohort does not represent all diabetes research or everyone with diabetes.

The evaluation provides evidence about the ranking’s behavior.

## Explanation-clarity feedback: pending

At this point, there was no participant feedback which has been collected or analyzed for this evaluation (n=0).

The proposed next step is to ask approximately 3–5 voluntary adult peers to try the tasks below. This would be a small  prototype sample for identifying confusing parts of the interface, rather than a representative survey. Before starting, I would explain that participation is optional, that they can skip tasks or stop at any time, and that I am testing the website rather than their knowledge. For privacy purposes, I would not collect names, contact details, demographic identities, or health information. Even with raw notes and any consent records, they would stay outside the public repository. 

| Task | Follow-up question |
| --- | --- |
| Search exercise diet and open a ranking explanation. | What does this score tell you, and what does it leave out? |
| Note the leading study, then emphasize recency. | What changed, and what on the page helps you explain it? |
| Compare two studies’ demographic tables. | What can you compare? What makes comparison difficult? What does “not reported” mean here? |
| Find the snapshot date and an original trial record. | How would you check whether the information has changed? |

For each task, I would record whether the person completed it independently, needed help, did not complete it, or skipped it. I would additionally ask for a clarity rating from 1 (very unclear) to 5 (very clear), with the option to skip, and write a short de-identified summary of their explanation.

I would let them try before helping and alternate which weight setting they try first across participants. I would look for whether they:

- Distinguish rank from study quality.
- Connect a changed score contribution to a changed position.
- Interpret missing information without assuming zero participants.
- Recognize that the data come from a dated snapshot.

After recording their first attempt, I would explain any misconceptions.

Once actual responses are available, I would report the participant count, task completion and skip counts, the median and range of ratings with the number who answered, and recurring misunderstandings with counts. I would include responses that disagree and avoid generalizing from such a small sample.

The protocol draws on [Phillips et al. (2021)](https://doi.org/10.6028/NIST.IR.8312) for explanation meaningfulness, accuracy, and limits, and [Moran and Rosala (2026)](https://www.nngroup.com/articles/usability-testing-101/) for realistic tasks and neutral facilitation.

These references guide the proposed feedback study; they do not establish that our explanations have already been validated. The website uses a fixed ranking rule, not a live AI model. 

## Technical checks

I ran the following commands in Codespaces on December 3, 2026:

| Check | Result |
| --- | --- |
| `npm ci` | Dependencies installed; npm reported zero vulnerabilities at that run |
| `npm run typecheck` | Passed |
| `npm test -- --run` | All 63 tests passed across six test files |
| `npm run build` | Passed |
| `npm run evaluate` | Completed on the 981-study snapshot and matched the reported results |

Four tests cover the new evaluation metrics, including empty and small result sets, overlap, movement direction, unavailable reporting, and inconsistent candidate lists. The remaining tests cover the existing search, ranking, data pipeline, validation, and demographic tables.

Passing these checks does not replace user feedback or a full interface and accessibility review.

## Release checks and remaining work

The initial verification was AI-assisted and checked the public site and data links, comparison selection and removal, the three-study limit, selection persistence through search changes, empty results, and keyboard adjustment of recency. It even found that the deployed trials file matched the evaluated dataset. 

These were checks completed while preparing the deliverable, rather than a separate manual review I personally performed. They were focused desktop checks, not a full mobile or accessibility audit. On top of this, my two evaluation references were added to both the public source registry and the data-build reference list so they are retained after a data rebuild. Together with the existing references, this gives 10 distinct important sources when the two AACT entries are counted once and individual trial-record citations are excluded. At the initial public-site check, the two new references had not yet been deployed.

The evaluation changes were committed and pushed to `feature/archi-evaluation` at commit `74e51d5`. This does not establish that they have been reviewed, merged, or deployed. This wording revision is a follow-up edit for review.

## Remaining work includes:

- Collecting explanation-clarity feedback, or keeping it clearly marked as pending.
- Obtaining Fabrizio’s independent review of the evaluation and release checks.
- Following up on the automated comparison interaction tests identified in Leena’s handoff.
- ~~Confirming the team’s maintenance/grading contact and final disclosure wording.~~ Done December 4, 2026: the contact is Fabrizio Malatesta (famalatesta@ucsd.edu), and the disclosure stays “Built with AI-assisted development.” See the README.
- Verifying deployment after an approved merge.

The existing archive plan keeps the snapshot dated if updates stop. Team approvals, recordings, and course submissions are separate from passing the technical checks.


## Reproducing the evaluation

The evaluation uses the existing search and ranking rules with the November 17, 2026 dataset. The queries and weight settings are saved in `scripts/evaluation/queries.json`.

From the repository folder, use Node 24 and run:

```bash
npm ci
npm run evaluate
```

To save the full results:

```bash
npm run evaluate -- --output /tmp/evaluation.json
```

The output includes study IDs, component scores, baseline and weighted ranks, rank movements, and the weights used. It also records the snapshot date, checkout commit, and file fingerprints so the inputs can be checked later.

If the dataset or scoring code changes, we plan on rerunning the evaluation and update this report. We will make necessary changes if we need to update the project in any sense. 
