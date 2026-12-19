# AI Learning Studio

Live: https://learning-ai-studio.netlify.app/

A local-first, interactive AI engineering study application for modules 2–7. Each of the 32 guided lessons includes theory, an adjustable simulation, editable Python, expected output and a challenge with hints and a worked answer. Designed for an experienced software engineer studying AI fundamentals.

Choose **EN** (English, the default) or **VI** (Tiếng Việt) in the header. You can switch during a lesson or a Python run. Both languages share the same code, example data, expected output, drafts and progress. The browser remembers your choice for this site when local storage is available.

Chọn **VI** ở đầu trang để học bằng tiếng Việt hoặc **EN** để chuyển về tiếng Anh. Bạn có thể đổi ngôn ngữ ngay cả khi Python đang chạy. Mã nguồn, kết quả và tiến độ học vẫn được giữ nguyên.

## Quick start (macOS, Linux, Windows)

Requirements: Python 3 for the local HTTP server, a modern browser (Chrome recommended), and internet access to jsDelivr for the Python runtime and packages. No npm, Docker, API key or database is required.

Place `studio.html`, `README.md`, `AGENTS.md` and `CODEX.md` in the same project directory. Open a terminal in that directory:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

On Windows, use `py -3` instead of `python3` if necessary. Open http://127.0.0.1:8080/studio.html. Stop the server with Ctrl+C. If port 8080 is occupied, use 8081 and change the URL accordingly. Keep the same origin to retain browser progress.

## Curriculum

| Module | Lessons | Proposed weeks | Topics |
|---|---:|---|---|
| 2 Mathematics | 8 | 1–4 | Vectors, matrices, SVD, probability, Bayes, correlation, derivatives, optimization |
| 3 Data Processing | 4 | 5–7 | NumPy masks, Pandas data quality, feature scaling, SQL splits and leakage |
| 4 Machine Learning | 5 | 8–12 | Regression, classification, trees, clustering, evaluation |
| 5 Deep Learning | 6 | 13–18 | Neural networks, backpropagation, CNN, segmentation, recurrence, attention |
| 6 AI Backend | 3 | 19 | Request validation, inference pipelines, batching, latency, throughput and model versioning |
| 7 Generative AI | 6 | 20–24 | Subword tokenization, embeddings, vector search, retrieval and evidence in RAG, LoRA, evaluation and safety |

The 24-week schedule assumes approximately nine hours per week. Study theory, adjust the simulator, predict the result, edit and run Python, complete the challenge, then mark the lesson complete. Completion is self-reported, not an assessment score.

Each lab shows which Python variable to change. Set it to the same value in the editor to compare results. If you have a saved draft, expand **View starter code without resetting your draft** to see the example.

For hands-on SQL, open **Data Processing → Training data pipelines**. The editable query uses eight synthetic days of rainfall. Pyodide loads SQLite on demand and runs the query in memory inside the browser worker. The connection closes after the query. No database setup is needed.

In **Machine Learning → Clustering and PCA**, run the starter with `b_km = 9`, then try 6 in both the lab and Python. Each layout starts with a sum of squared distances of 54 km². After one update, the totals are 21 and 53 km² respectively. The sites stayed in place, so the first principal component still accounts for 97.76% of their variance.

In **Deep Learning → Backpropagation**, start with `weight = 2`. One update changes the weight to 2.9 and reduces the loss from 9 to 0.09. Try −0.5 and 3 in both the lab and Python. The gradient is zero in both cases. Use the prediction and loss to explain why only one of them fits the example.

The Deep Learning labs use small, explicit calculations in Python and NumPy. They include a hand-set image filter, fixed segmentation scores, a scalar LSTM with constant gates and one attention head with synthetic rainfall values. No model download is required.

The **AI Backend** labs run locally. **Model serving** validates a synthetic parcel request and converts its area to hectares. **Model versioning** compares estimates on four parcels and applies a response time limit. Both use the same baseline model. The timing examples use assumed values and make no requests to a prediction service.

In **AI Backend → Inference optimization**, set `batch_size = 8` in both the lab and Python. The first request waits 28 ms for the batch to fill and 26 ms for processing. The last request waits only 26 ms. Try batch sizes 5 and 10 to see why either processing capacity or latency could rule out a batch size.

In **Generative AI → RAG**, try `top_k = 2` in both the lab and Python. Record A has no species and B is for another park, so the lookup returns `Abstain`. Raise `top_k` to 3. Record C identifies the tree as `elm` and appears as the only supporting source. The exercise separates retrieval from evidence checking using a deterministic lookup. It omits the generation step of full RAG.

The other **Generative AI** labs use two hand-written subword merges, supplied feature vectors, exact nearest-neighbor search, constructed LoRA factors and six synthetic evaluation cases. They run locally without training or calling a language model. The safety example illustrates a policy decision on those cases only.

## Architecture

`studio.html` contains the bilingual curriculum, HTML/CSS/JavaScript, Canvas simulations, a Python textarea and a Web Worker running Pyodide 0.27.7. The worker loads packages inferred from imports. Browser localStorage stores drafts (`ai-studio-drafts`), completed lessons (`ai-studio-done`) and the language preference (`ai-studio-language`). The first Python execution may take time while dependencies download. No server-side Python execution occurs.

## Verify the installation

1. Open the application and confirm six modules and 32 lessons.
2. Open Vectors and dot products; move the angle slider and observe the cosine similarity.
3. Replace the example temporarily with `print(2 + 3)` and click Run. Expect `5`.
4. Reset the example, run it and expect dot product and cosine similarity near `0.6`.
5. Run a Pandas example; verify package loading and output.
6. Run `while True: pass`, click Stop, then run `print(42)` to verify recovery.
7. Edit a draft and mark a lesson complete; reload and verify both persist.
8. Choose **VI**, move the slider and switch to **EN**. Check that the lesson, slider value, draft and completion stay the same. Choose **VI** again and reload to check the saved language.

These are manual acceptance checks, not a claim that they have already passed.

## Troubleshooting

| Problem | Action |
|---|---|
| Page not found | Run the server from the directory containing studio.html. |
| Python remains loading | Check internet, browser console and network access to cdn.jsdelivr.net. |
| Import error | Check Pyodide package support; native CPython wheels may not work in WebAssembly. |
| Long-running code | Click Stop; the worker is terminated and recreated on the next run. |
| Progress missing | Check browser profile, origin, private browsing and storage settings. |
| Port occupied | Use another port; note that storage is origin-specific. |

## Development with Codex

From the project directory, run `codex` (assuming Codex CLI is installed and authenticated). Use the continuation prompt in `CODEX.md` after checking the current checkpoint. Codex should read `AGENTS.md` before editing. The Machine Learning examples fit a regression line and search for a decision stump on small synthetic datasets. The logistic example uses fixed weights. LLM inference and automated grading are outside the current implementation.
