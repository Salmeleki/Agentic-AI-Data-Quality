# Agentic AI for Data Quality and Governance

## 1. Project Overview
University data can contain missing values, duplicate identifiers, invalid emails, inconsistent departments and outdated records. This project assesses synthetic university datasets and produces quality scores and remediation recommendations. Its target users are data stewards, data governance teams and quality analysts. Specialized AI agents separate planning, interpretation and review, while deterministic Python rules calculate the scores.

## 2. Project Structure

| File | Purpose |
|---|---|
| `Colab.ipynb` | Interactive notebook with setup, security, live execution and monitoring |
| `main.py` | Validation, metrics, agent orchestration and reporting |
| `sample_data.csv` | Synthetic demonstration dataset |
| `requirements.txt` | Python dependencies |
| `test_project.py` | Automated tests |
| `test_results.txt` | Offline test evidence |
| `README.md` | Project documentation |
| `live_outputs/` | Generated reports, scores and execution logs |

## 3. Architecture Diagram

```mermaid
flowchart TD
 U[CSV or XLSX upload] --> V[Input validation and injection screening]
 V --> L[Local Python processing]
 L --> M[Masked preview in notebook]
 L --> P[Planner agent via Groq]
 P --> Q[Deterministic quality metrics]
 Q --> W[Worker agent via Groq]
 W --> R[Reviewer agent via Groq]
 R --> D{Valid recommendations and approval?}
 D -->|Yes| F[Final report and visualization]
 D -->|No, attempts remain| Q
 D -->|Retry limit reached| E[Failure]
```

## 4. Workflow and Reasoning
The planner proposes the six required checks. Python validates the plan and calculates metrics locally. The worker interprets aggregate scores; the reviewer evaluates the report. The engine accepts valid recommendations only when the reviewer approves, otherwise it retries up to three attempts. This implements a Plan-and-Execute pattern with a review/retry loop. Execution events are recorded in `execution.json`.

## 5. Agents and Their Roles

| Agent | Responsibility |
|---|---|
| Planner | Return the required quality checks in structured JSON |
| Worker | Interpret scores and recommend remediation |
| Reviewer | Decide whether the report is acceptable |

The six dimensions are completeness, uniqueness, validity, consistency, timeliness and accuracy. Accuracy is measured against the supplied reference department, not an independently verified source. Timeliness uses a 365-day window. Overall quality is the unweighted mean of the six scores.

## 6. Technologies and AI Tools
Python, Pandas, Matplotlib, Google Colab, Groq API, Groq Python SDK, `openai/gpt-oss-120b`, JSON and unittest. The successful earlier live demonstration used the SDK through a notebook override. This release integrates the SDK directly into main.py; live execution of the revised release remains to be verified.

### Security and Guardrails
- The engine checks file type, size (5,000,000 bytes), nonempty data and exact schema.
- Pattern-based prompt injection screening rejects matching input values; this is not comprehensive attack detection.
- The additional notebook masking cell is designed to hide identifiers and emails in the displayed preview; its successful execution still needs verification.
- Raw records remain in the Python processing environment; the engine constructs agent inputs from fixed schema information, aggregate metrics and controlled review feedback. Masking is for display, not a replacement for the original data used in local calculations.
- The engine checks recommendation structure and screens recommendations against its attack pattern.
- Use synthetic data only. Never publish API keys or personal records. Colab is a cloud environment, not an on-premises deployment.

## 7. Installation and Setup
Open `Colab.ipynb` in Google Colab. Install dependencies using its setup cells, including `pip install groq`. Add `GROQ_API_KEY` in Colab Secrets and enable notebook access. Do not put the key in source code. For offline local execution:

```bash
pip install -r requirements.txt
python main.py sample_data.csv --mock
python -m unittest -v test_project
```

## 8. How to Run
1. Run the notebook setup cells.
2. Upload `sample_data.csv` or a synthetic CSV/XLSX with exactly these columns: `id`, `role`, `email`, `department`, `reference_department`, `updated`.
3. Run the corrected security and masking cell and security test. Stop if validation fails.
4. Run the live agents cell using `openai/gpt-oss-120b` and `mock=False`.
5. Review the report, quality chart and execution log. Download the generated outputs.

### Demonstration Evidence
The observed live Colab run completed all three agent calls with six records and one attempt. Scores: completeness 97.22%, uniqueness 66.67%, validity 66.67%, consistency 83.33%, timeliness 83.33%, accuracy 83.33%; overall 80.09%. These are demonstration results, not production benchmarks. Timeliness may change with the execution date. The earlier offline run passed five tests (normal, invalid input, attack, failure and retry). The revised release also passed all five offline tests (see test_results.txt). The latest notebook masking and live end-to-end execution have not yet been verified.

### Monitoring
The engine writes `report.json`, `scores.csv` and `execution.json` to the output directory. The execution log records stages, tool calls, completion, elapsed time, decisions and failures. The notebook visualization cell is intended to save `quality_chart.png`.

## 9. Future Improvements
Support flexible schemas, stronger injection detection, expanded PII detection, more domain-specific recommendations, independent reference data, larger synthetic test datasets and automated regression tests. Validate a clean-runtime live run of the integrated SDK implementation.

## 10. SDAIA Academy GitHub Repository Link
[Official SDAIA Academy GitHub](https://github.com/SDAIAAcademy)
