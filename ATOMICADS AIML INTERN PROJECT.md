# Contextual Targeting Feedback Loop
### AtomicAds AI/ML Internship Assignment

## 1. Project Overview

The Contextual Targeting Feedback Loop is a Python-based project designed to evaluate URL targeting quality for digital advertising campaigns.

The system analyses matched and missed URLs, estimates their relevance to a homebuilder advertising campaign, identifies potential false positives and missed opportunities, and generates recommendations for human review.

The solution combines URL-based scoring, webpage metadata analysis, target auditing, and a human feedback workflow.

## 2. Problem Statement

An advertising campaign may match irrelevant webpages or miss pages that are relevant to its target audience.

For this assignment, the campaign is for a US homebuilder selling newly built single-family homes and townhomes.

The system aims to:

- Identify potentially irrelevant matched URLs.
- Discover relevant URLs missing from existing targeting.
- Estimate the traffic impact of recommendations.
- Support human review before targeting changes.
- Establish a repeatable feedback and monitoring process.

## 3. Technologies Used

- Python
- Pandas
- Requests
- BeautifulSoup (where used by the fetching modules)
- CSV data processing
- Rule-based relevance scoring
- Webpage metadata extraction

## 4. Input Datasets

The project uses three input CSV files:

| File | Description |
|---|---|
| `target_list.csv` | Existing targeting entries |
| `match_log.csv` | URLs matched by existing targets |
| `miss_log.csv` | URLs not matched by existing targets |

The datasets contain 1,000 target entries, 10,000 matched URL records, and 10,000 missed URL records.

The `sampled_count` field represents a 1-in-10 sample. Estimated traffic is calculated as:

`estimated traffic = sampled_count × 10`

## 5. Project Structure

```text
atomicads aiml project/
│
├── data/
│   ├── target_list.csv
│   ├── match_log.csv
│   └── miss_log.csv
│
├── outputs/
│   ├── page_cache/
│   ├── scored_matches.csv
│   ├── scored_misses.csv
│   ├── page_details.csv
│   ├── content_scored_misses.csv
│   ├── scoring_validation.csv
│   ├── audited_matches.csv
│   ├── target_audit.csv
│   ├── final_match_audit.csv
│   ├── url_recommendations.csv
│   ├── miss_url_recommendations.csv
│   ├── target_recommendations.csv
│   ├── recommendations.csv
│   ├── human_feedback.csv
│   └── feedback_summary.csv
│
├── src/
│   ├── preprocessing.py
│   ├── scoring.py
│   ├── scoring_validation.py
│   ├── page_fetcher.py
│   ├── content_analysis.py
│   ├── audit_matches.py
│   ├── target_audit.py
│   ├── fetch_audit_pages.py
│   ├── classify_audit_pages.py
│   ├── finalize_audit.py
│   ├── final_recommendations.py
│   ├── format_required_outputs.py
│   ├── format_recommendations.py
│   ├── feedback_loop.py
│   └── apply_feedback.py
│
├── outputs/
├── main.py
├── check_outputs.py
├── requirements.txt
└── README.md
```

## 6. Methodology

### 6.1 URL Preprocessing and Matching

The preprocessing module normalizes URLs and compares them against existing targeting entries.

Matching follows exact and path-boundary prefix rules. When multiple targets match, the most specific matching target is selected.

### 6.2 URL-Based Relevance Scoring

Each URL receives an initial relevance score from 0 to 100.

The scoring process considers:

- Domain relevance.
- URL path and keyword signals.
- Positive campaign-related terms.
- Negative or irrelevant topic signals.

The system assigns relevance categories:

| Score | Classification |
|---|---|
| 70–100 | Highly Relevant |
| 50–69 | Potentially Relevant |
| 35–49 | Uncertain |
| 0–34 | Likely Irrelevant |

These are rule-based thresholds, not measured model-accuracy levels.

### 6.3 Webpage Fetching and Content Analysis

The crawler selects a limited set of missed URLs for additional analysis.

It uses:

- Robots.txt checks.
- Redirect handling.
- Per-domain request rate limiting.
- Response caching.
- Fetch status tracking.

Available webpage titles and descriptions are analysed using campaign-related positive and negative terms.

For pages with usable metadata, the final score combines:

- 40% URL relevance score.
- 60% content relevance score.

Pages without usable content metadata are not treated as confirmed irrelevant. They remain pending or require manual review.

### 6.4 Scoring Validation

The scoring validation module compares URL-only scores with content-based scores for pages where content metadata is available.

It calculates:

- Average URL score.
- Average content score.
- Average absolute score difference.
- Number of pages with score changes of at least 10 points.

This measures score changes, not classification accuracy or precision.

### 6.5 Matched URL Auditing

The audit modules identify potentially irrelevant matched URLs and associate them with their matched target entries.

Target-level analysis aggregates URL counts, estimated traffic and audit signals to prioritise targets for investigation.

Recommendations are treated as candidates for human validation, not confirmed targeting errors.

### 6.6 Missed URL Discovery

The missed URL analysis evaluates URLs that were not matched by existing targeting.

Potentially relevant pages are identified for addition candidates. Uncertain pages are sent for manual review.

Recommendations can be considered at page, section or site level depending on the evidence available.

### 6.7 Final Recommendation Engine

The final recommendation engine produces:

- URL-level recommendations.
- Missed URL recommendations.
- Target-level recommendations.
- The required `recommendations.csv` output.

The required recommendation columns are:

`target, action, level, score, url_count, sampled_count, reason`

Actions include:

- `ADD`
- `REMOVE`

All changes require human approval.

### 6.8 Human Feedback Loop

The feedback module creates a human feedback template.

Reviewers can record decisions such as:

- Keep
- Remove
- Manual Review

The feedback application module applies these decisions and generates updated feedback summaries.

The current implementation applies human decisions to output data; it does not automatically retrain a machine-learning model.

## 7. Current Implementation Results

The following results were observed during the latest project runs.

| Metric | Result |
|---|---:|
| Matched URLs processed | 10,000 |
| Missed URLs processed | 10,000 |
| Matched URLs with scores | 10,000 |
| Missed URLs with scores | 10,000 |
| Missed URLs with usable fetched metadata | 84 |
| URLs requiring fetch/manual review | 28 |
| Missed URLs still pending content analysis | 9,888 |
| Potentially relevant missed URL candidates | 2 |
| Uncertain missed URLs | 8 |

### Recommendation Results

| Recommendation | Count |
|---|---:|
| REMOVE candidates | 4 |
| ADD candidates | 2 |
| Matched URLs requiring manual review | 11 |
| Missed URLs requiring manual review | 8 |

These are results from the current heuristic pipeline and limited content sample. They are not independently verified campaign outcomes.

## 8. Output Validation

The `check_outputs.py` script checks the required CSV files.

Validation includes:

- Required column availability.
- Missing values.
- Score ranges.
- Duplicate URLs.
- Valid recommendation actions.
- Valid recommendation levels.

The latest validation completed successfully:

- 10,000 scored matched URLs.
- 10,000 scored missed URLs.
- 6 recommendation records.
- No missing required output values.
- No invalid actions or levels.
- No duplicate scored URLs.

## 9. Production Feedback Loop Design

For a production advertising environment, the system should operate as an offline analysis and recommendation pipeline rather than crawling webpages during live bid requests.

A proposed workflow:

1. Collect matched and missed URL samples.
2. Process URLs in scheduled batches.
3. Reuse cached URL and content scores.
4. Fetch only selected URLs that need additional analysis.
5. Apply relevance thresholds.
6. Send uncertain and high-impact decisions for human review.
7. Apply approved targeting updates.
8. Monitor campaign performance and topic changes.
9. Repeat the process on a scheduled basis.

### Scaling to 100 Million Bid Requests

The design should avoid running webpage crawlers or expensive content analysis during every bid request.

Instead, precomputed scores and approved targeting rules should be stored in a fast lookup system.

Important considerations include:

- Batch processing and distributed workloads.
- Caching and deduplication.
- Per-domain crawling limits.
- Monitoring processing latency and cost.
- Human review for uncertain recommendations.
- Tracking false positives and missed opportunities.

Actual production costs and latency require benchmarking against the chosen infrastructure and workload.

## 10. Limitations

- The current relevance scoring is rule-based rather than a trained semantic machine-learning model.
- Only a small selected sample of missed URLs has usable fetched metadata.
- Some websites block automated access or provide incomplete metadata.
- Keyword-based classifications can produce false positives and false negatives.
- Recommendations require human validation before implementation.
- Production-scale cost and latency have not yet been benchmarked.

## 11. Future Improvements

With additional development time, the project could be improved through:

- Larger but policy-compliant content samples.
- Better extraction of webpage text and metadata.
- Semantic text classification.
- Evaluation using manually labelled validation data.
- More robust site, section and page aggregation.
- Automated monitoring and scheduled reporting.
- Production-scale performance and cost benchmarking.

## 12. Conclusion

The project implements an end-to-end contextual targeting analysis workflow covering URL preprocessing, relevance scoring, selected webpage metadata analysis, matched URL auditing, missed URL discovery, recommendation generation and human feedback.

It provides a foundation for identifying potential targeting improvements while keeping human approval and validation central to the process.
