# guadian-ondevice

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/runs-dark.png">
  <img src="docs/assets/runs-light.png" alt="Human-reviewed accuracy against missed risky pages for runs 3 to 6 and the teacher. Run 6 is the first run inside the target region set before it was trained.">
</picture>

<sub>Human-reviewed accuracy (156 cases) against missed risky pages (of 188). The target box was set before run 6 was trained. Source: [Evaluation Report](ml/reports/llm/evaluation-report.md)</sub>

guadian is a digital harm prevention service for seniors, built in the SKT FLY AI bootcamp. Focusing on the judge stage of its detect → judge → intervene pipeline, this personal project redesigns the original server-based judgment to run on the device.

## Why on-device

In the original design, a server collected the ad's landing page and sent it to an external LLM API, which assigned the risk level directly. Users' browsing history left the device, and judgment stopped whenever the server or network failed.

Here, a fine-tuned model runs inside the app with llama.cpp. No URL or page content is sent to a server or an LLM API for judgment.

## Approach

The first runs fine-tuned Qwen3-1.7B with LoRA to classify the risk level directly. Adding data and aligning labels made accuracy worse, not better. And because the policy lived inside the model, every policy change meant relabeling, retraining, requantizing and re-evaluating.

Run 6 splits the work in two:

- **The model** answers six factual questions about the page: impersonation claims, sign-in request, payment request, investment solicitation, reward pressure, and content-farm signals.
- **A verdict table** ([verdict_table.json](ml/runtime/verdict_table.json)), shared by the app and the ML code, maps those answers to a risk level.

Human-reviewed accuracy rose from 72.4%, the best direct-classification run, to 78.8%. A policy change now needs only an edit to the table and a re-evaluation.

## Results

| Run | Change | Outcome |
| :-- | :-- | :-- |
| 1 | QLoRA on a 4-bit base | Accuracy dropped after merging and GGUF export |
| 2 | LoRA on the fp16 base | Output stable, but Q4_K_M agreed with f16 only 65.3% of the time |
| 3 | 5 epochs, effective batch 8 | Quantization fixed; 72.4% human-reviewed accuracy |
| 4 | 2,094 cases, risky cases repeated | Fewer missed pages, more false alarms. Not adopted |
| 5 | Run 4 with aligned labels | Fewer false alarms, more missed pages. Not adopted |
| **6** | **Six questions + verdict table** | **Current model** |

Runs 4 and 5 showed that overall accuracy alone cannot pick a model. Missed pages, false alarms, quantization stability and label alignment each need their own measurement.

| Run 6, Q8_0 | Result |
| :-- | --: |
| Human-reviewed accuracy | 78.8% of 156 |
| Missed risky pages | 24 of 188 |
| Test accuracy | 92.0% of 414 |
| False alarms on Tranco top sites | 2 of 62 |
| OpenPhish pages rated low risk | 11 of 43 |
| Agreement with teacher answers | 92.3% |

The data is split by site, so no test site appears in training. Every score can be regenerated from the committed records.

## Quantization

Run 6 ships as Q8_0 (1.83 GB). Q4_K_M reaches the same accuracy, but its recall on impersonation claims is 11.1 points lower (68.9% vs. 80.0%). Q8_0 costs 1.03–1.18× latency per verdict on an arm64 emulator. See the [quantization agreement chart](docs/assets/quant-light.png) for how run 3 fixed the drop seen in run 2.

## Getting started

1. **Build and test the app.** llama.cpp is fetched at build time from a pinned, SHA256-verified release.

   ```bash
   ./gradlew test && ./gradlew :app:installDebug
   ```

2. **Add the model.** The GGUF file is not distributed. Without it, the LLM stage reports "not loaded" and verdicts default to unknown.

   ```bash
   adb push guadian-qwen3-1.7b-run6-Q8_0.gguf /data/local/tmp/guadian.gguf
   adb shell run-as com.guadian.ondevice sh -c 'mkdir -p files/models && cp /data/local/tmp/guadian.gguf files/models/guadian.gguf'
   adb shell rm /data/local/tmp/guadian.gguf
   ```

3. **Set up the ML workspace** (Python 3.11+): `pip install -e "ml[llm]"`. See the [ML README](ml/README.md) for data, training and evaluation.

| Path | Contents |
| :-- | :-- |
| app/ | Android app and the Shield accessibility service |
| core/ | Verdict pipeline, page inspection, prompts, llama.cpp runtime |
| ml/ | Data, training, evaluation records, runtime files |
| reference/ | Original guadian reference material |

## Limitations

This is a research baseline, not validated for production.

- Latency and memory were measured on an arm64 emulator only, not on physical devices.
- 11 of 43 opened OpenPhish pages are still rated low risk.
- The final label review focused on run 6's disagreements, which favors run 6 in comparisons with earlier runs.
- All human-reviewed labels come from a single annotator; inter-annotator agreement was not measured.
- Shield currently covers browser link clicks only, not in-app WebViews or native ad surfaces.

## More

[Technical Report](docs/technical-report.md) · [Evaluation Report](ml/reports/llm/evaluation-report.md) · [Model Card](ml/docs/llm/model-card.md) · [Dataset](ml/docs/llm/dataset.md) · [Verdict Design](docs/design.md) · [Architecture](docs/architecture.md)
