# course_planning

Knowledge-Grounded University Course Planning and Prerequisite Advisory System. AI-3001 Knowledge Representation and Reasoning, Ms. Mehreen Javaid. Team: Afaan Sohail (24i-0081), Hassan Tariq (24i-2555), Diya Hurmat (24i-0094).

The pipeline is question -> KG retrieval and multi-hop reasoning -> retrieved context -> LLM answer with inspectable evidence. The UIUC Fall 2026 catalog and curated BS CS requirements are a frozen snapshot. Student records are synthetic. Eligibility is an encoded-prerequisite verdict, not official registration permission.

## Repository and submitted version

Shared repository: https://github.com/AfaanSohail/course_planning . Demonstrate the same committed implementation identified in `report/submission.json`. After the final pull request is merged, record the resulting main commit hash in the submitted PDF and demonstrate that version. A commit cannot contain its own hash. The hash can be recorded in the final report outside Git without requiring another repository push.

The latest instructor announcement requires the system to run live on the configured laptop. A video is optional backup evidence. Screenshots and saved responses do not replace live execution. Each member must explain their own code and contribution. Instructor account: `mehreenjavaid75-collab`; invitation acceptance must be confirmed in GitHub settings.

## Layout

- `iteration1/`: source CSVs, original ETL/parser, ontology, RDF, original report and images.
- `reasoning/`: four multi-hop templates, evidence traces, validation and measured outputs.
- `app/`, `prompts/`, `config/`: entity linking, retrieval, LLM client and credential-free profiles.
- `evaluation/`: original-question instances, expected rows, raw A/B answers, grading and comparison.
- `explainability/`: labelled graph facts, computed conclusions and generated text.
- `report/`: consolidated report source, metadata and existing screenshots.
- `scripts/`: reproduction, inference checks and review helpers.

## Python setup

Use Python 3.11 or 3.12. Run from this repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock.txt
env -u PYTHONPATH -u PYTHONHOME PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest -q
```

On Windows use `.venv\Scripts\Activate.ps1`. The `env -u` form is for Linux/macOS; Windows users should remove inherited PYTHONPATH/PYTHONHOME and set PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 in their shell. The prepared ThinkPad checkout can reuse its existing tested environment. No model weights or API keys belong in Git.

## ThinkPad local model profile

Ollama and cached Qwen3 4B Instruct weights were previously run on this laptop using a project-local runtime. They are not installed as a global `ollama` command. The persistent cache is `../.local_runtime/`, outside the repository. It must remain on the laptop. On another machine install Ollama using https://docs.ollama.com/quickstart and download the model; a Git clone alone does not contain the external runtime or weights.

The ThinkPad demo profile uses 4,096 context tokens, a 3,000-character retrieval budget and 512 output tokens. It differs from the scored Kaggle profile. Copy it only to the ignored local configuration:

```bash
cp config/review_laptop.example.json config/local.json
```

Before starting the server, check `http://127.0.0.1:11436/api/tags` with a browser or `curl --fail --silent --show-error http://127.0.0.1:11436/api/tags`. If it already responds with the expected review model, skip starting a second server. The committed starter has no read-only check option and should only be launched when that port is unused. Leave its terminal open when it starts the server. In another terminal in this same checkout:

```bash
source .venv/bin/activate
python -m app --config config/local.json
```

The API key environment-variable name in sample configs is not a credential. The local Ollama profiles do not require an API key. For hosted providers, configure the endpoint/model locally and use environment variables for credentials.

**Observed limitation:** the short MATH241 readiness question completed in about 99 seconds on the CPU. A CS421 readiness attempt was malformed and output-truncated. Both are preserved under `report/`; neither is part of the scored Kaggle experiment. Warm-up does not guarantee a fast or correct unseen answer. The router supports specific question families; questions outside them receive an insufficient-evidence response even when a human could query related graph data.

## GraphDB and Protege

Both applications are external dependencies. On the configured ThinkPad:

```bash
docker start graphdb
```

Wait for http://localhost:7200, then select `Project_uiuc`. Its OWL2-RL repository contains the submitted KG. Open `iteration1/Ontology/uca_ontology.ttl` in Protege. For a new GraphDB repository import only `iteration1/RDF_Knowledge_Graph/uiuc_course_kg.ttl`, because it already contains the ontology. Do not run the ETL or reimport the KG merely to start a demonstration.

The 26 November readiness record is historical evidence. It does not assert that services are currently running. Recheck the actual laptop before the live review.

## Live demo and runtime query edits

Follow `REVIEW_DEMO.md` for the team walkthrough. The original report Section 5.1 and schema tables document the conceptual T-Box/A-Box design. Use the concrete source-row example below as an additional live demo step. All 21 original SPARQL query files are in `evaluation/queries/` (15 CQ queries and 6 inference queries).

```bash
python -m reasoning prerequisite_chain --course CS421
python -m reasoning eligibility --student S003 --course CS421 --term 2026-fa
python -m scripts.inference_examples
python -m app 'What is the weather for CS 421?' --config config/local.json
```

The inference helper writes a new evidence file; the app can answer interactively. For a read-only inspection, open the existing saved files instead. A saved file or screenshot is not a fresh LLM call.

## Source-data example and runtime query edit

In `iteration1/Dataset/course-catalog.csv`, locate Subject=CS, Number=421, CRN=72203 and Type Code=DIS. Its Name contains `Programming Languages &amp; Compilers`; the graph title decodes the HTML entity. Show the mapping in `iteration1/Code/build_kg.py` and these existing entities: `course/CS421`, `offering/CS421/2026-fa` and `section/2026-fa/72203-DIS`.

Inspect their stored links in GraphDB with inference disabled:

```sparql
BASE <https://example.org/uiuc-course-advisor/resource/>
PREFIX uca: <https://example.org/uiuc-course-advisor/ontology#>
SELECT ?title ?offering ?term ?section ?crn WHERE {
  <course/CS421> uca:courseTitle ?title ; uca:hasOffering ?offering .
  ?offering uca:offeredInTerm ?term .
  ?section uca:sectionOf ?offering ; uca:crn ?crn .
  FILTER(STR(?crn) = "72203")
}
```

Focus on the DIS section; other recorded sections can share a CRN. For a safe runtime change, remove the CRN filter and rerun, then change CS421 to CS440 and rerun. Display the actual results rather than promising a fixed count. These SELECT changes do not modify the graph. Use `SELECT (COUNT(*) AS ?triples) WHERE { ?s ?p ?o }` with inference disabled to show the asserted triple count. The supplied local Turtle contains 28,638 triples.

## Evaluation and evidence

Selected run: `evaluation/results/qwen3_trial3_kaggle/`. It contains twenty actual responses, the frozen question/expected-row snapshot, model identity, settings, prompt hashes, raw requests/responses, grades, notes and generated comparison/summary. Recorded strict scores are 0/10 for A and 6/10 for B. Read the actual per-claim review notes; a truthful refusal may fail correctness without hallucinating. Reviewer assignments were supplied by the team and should be checked by the named members.

```bash
python -m evaluation.score --run-id qwen3_trial3_kaggle
```

This regenerates scoring outputs, not model answers. Do not rerun the LLM into the completed ID or change archived answers. A new experiment needs a new run ID and matching A/B model/settings. See `evaluation/SCORING.md`.

## Data preparation and report

The supplied files are ready for use. Optional reproduction commands write separate outputs:

```bash
python -m scripts.reproduce_iteration1
python -m reasoning.evaluate
python -m scripts.validate_retrieval
python -m report.build
```

The original RDF remains authoritative. Graph membership checks and SPARQL agreement validate implementation, not every prerequisite parse or university policy. `report/consolidated_report_DRAFT.pdf` remains a draft until the real submitted source hash and other required evidence are complete. The new demo announcement makes a video optional. However, the report builder currently committed on main still enforces the older video-URL check, as well as the final source hash and evidence checks. This README-only update does not change that code. Consequently, the following automated final build may remain blocked if no video URL is supplied:

```bash
python -m report.build --final
```

Only the consolidated PDF goes to Classroom. Confirm instructor repository access. Bring the conceptual model, data, executable environment and evidence for the live viva.

## Attribution

References are in `reasoning/RESEARCH.md`, `app/RESEARCH.md` and the report. ChatGPT was used to assist with code, documentation and prompts and to cite external resources. Members must understand, reproduce and defend their own contributions. Git history supports contribution claims; a planned schedule or a reviewer name alone does not establish authorship or completed review.
