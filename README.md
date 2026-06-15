# GPR VLM Benchmark

## Benchmarking Vision-Language Models for Training-Free Interpretation of Ground Penetrating Radar B-Scans for Subsurface Damage Assessment in Transportation Infrastructure


Ground Penetrating Radar (GPR) is widely used for non-destructive assessment of transportation infrastructure, but radargram interpretation traditionally relies on professional expert judgment, limiting efficiency, scalability, and consistency. While deep learning has automated GPR defect recognition, these methods typically require large annotated datasets and task-specific training.

This study evaluates the capacity of modern **Vision-Language Models (VLMs)** for **training-free (zero-shot) interpretation** of GPR B-scan radargrams using the publicly available **TIGPR benchmark dataset**, comprising 7,169 expert-annotated 2D radargram images from transportation infrastructure in Guizhou, Jinhua, and Nanjing, China, across five categories: **Crack, Interlayer Bonding Deficiency, Loose, Void, and No Damage**.

---

## ✨ Key Contributions

- An organized benchmark of vision-language models for GPR-based transportation infrastructure assessment using the **TIGPR dataset**.
- Assessment of VLM capability across **binary damage detection, five-class defect classification, and descriptive reasoning**.
- A **structured prompt-based framework** ensuring consistent and interpretable model responses across all evaluated VLMs.
- **Confidence calibration and error analysis** to assess model reliability for safety-critical applications.
- Insights into the strengths and limitations of VLMs for subsurface anomaly interpretation, identifying directions for future research.
- **Expert-prepared ground truth annotations** for all 7,169 TIGPR images to support accurate benchmarking and detailed error analysis.

---

## 📊 Dataset

This study uses 2D B-scan images from the **TIGPR** dataset (Liu et al., 2024/2025), totaling **7,169 images** across five categories:

| Category | Samples |
|---|---|
| Crack | 1,224 |
| Interlayer Bonding Deficiency | 2,020 |
| Loose | 2,100 |
| Void | 305 |
| No Damage | 1,520 |

Data was collected from three regions in China, each with distinct geological and infrastructural conditions:

- **Guizhou (Karst Region)** — porous, fractured limestone prone to underground voids and fractures.
- **Jinhua (Zhejiang)** — sedimentary basin with soft soils, vulnerable to settlement.
- **Nanjing (Jiangsu)** — urban area with high traffic volumes and soft alluvial deposits, vulnerable to ground deformation.

For binary damage detection, Crack, Interlayer Bonding Deficiency, Loose, and Void are grouped as **Damage**, with No Damage as the second class. For the multi-class task, all five labels are used directly.

---

## 🧠 Method Summary

Each 2D B-scan image is paired with a structured prompt and applied to a VLM in a **zero-shot setting** — no fine-tuning, augmentation, or task-specific training. Models receive only the radargram image and instruction prompt (no numerical GPR signal values, acquisition parameters, or metadata).

**Evaluated VLMs:**

| Model | Provider | Role |
|---|---|---|
| ChatGPT-4.1 | OpenAI | High-capability model for binary damage detection and visual reasoning |
| ChatGPT-5.4 Mini | OpenAI | Lightweight model for scalable structured inference |
| Claude Sonnet-4.7 | Anthropic | Reasoning-focused model for damage-class identification |
| Claude Haiku-4.5 | Anthropic | Lightweight baseline model |
| Gemini 2.5 Flash Lite | Google | Fast multimodal baseline |

**Structured response format** — each model output is parsed into five fields:

- **Answer** — binary output (Damage / No Damage)
- **Damage Class** — five-class prediction
- **Confidence** — Low / Medium / High
- **Signal Pattern** — description of the observed radargram pattern
- **Anomalous Region** — description of the abnormal region/location

**Evaluation pipeline:**

1. **Classification evaluation** — accuracy, precision, recall, and F1-score (macro and weighted) for binary and five-class tasks, with confusion matrices for misclassification analysis.
2. **Confidence calibration analysis** — accuracy stratified by model-reported confidence level, identifying overconfident incorrect predictions.
3. **Text-based explanation evaluation** — BLEU, ROUGE-L, and cosine similarity comparing VLM-generated Signal Pattern / Anomalous Region descriptions against expert ground truth.
4. **Error analysis** — false negatives, false positives, wrong-class predictions, and confident-wrong predictions, with class-wise difficulty assessment.

---

## 📈 Results Highlights

| Model | Answer Acc. (%) | Answer Weighted F1 (%) | Damage-Class Acc. (%) | Damage-Class Macro F1 (%) | Damage-Class Weighted F1 (%) | Uncertain Rate (%) |
|---|---|---|---|---|---|---|
| **GPT-4.1** | **82.24** | **83.55** | 40.54 | 35.37 | 36.80 | 0.63 |
| GPT-5.4 Mini | 75.03 | 82.04 | 39.95 | 33.47 | 37.13 | 18.64 |
| **Claude Sonnet-4.7** | 75.73 | 74.70 | **42.61** | **38.62** | **44.29** | 11.81 |
| Claude Haiku-4.5 | 29.47 | 42.65 | 17.24 | 21.11 | 22.40 | 60.44 |
| Gemini 2.5 Flash Lite | 11.98 | 21.04 | 5.94 | 12.41 | 9.25 | 87.15 |

- **GPT-4.1** achieved the strongest binary damage-detection performance (82.24% accuracy, 83.55% weighted F1), but dropped sharply on exact defect classification (40.54%).
- **Claude Sonnet-4.7** achieved the best multi-class damage-identification performance (42.61% accuracy, 44.29% weighted F1), showing more balanced defect-label assignment.
- **GPT-5.4 Mini** produced the best expert-aligned text-based reasoning and explanations.
- **Gemini 2.5 Flash Lite** and **Claude Haiku-4.5** showed the weakest overall performance, with very high uncertain-prediction rates (87.15% and 60.44% respectively).
- **Loose** and **Void** defect types remained difficult to differentiate due to high visual overlap with other damage categories, leading to high-confidence wrong predictions — a key reliability limitation.

**Overall finding:** Binary damage detection is significantly more reliable for current VLMs than precise multi-class defect classification. VLMs show promise as **supportive tools** for preliminary GPR-based damage assessment but should complement, not replace, expert interpretation in safety-critical applications.

---

## 🚀 Code

> 🔧 Code release coming soon.

This section will include:
- TIGPR dataset loading & preprocessing
- Structured prompt templates for all five evaluated VLMs
- Response parsing and label-extraction utilities
- Classification, confidence calibration, and explanation-quality evaluation scripts
- Error analysis and visualization notebooks

---

## 🖼️ Visualizations

<!-- Add comprehensive figures here, e.g.: -->
<!--
![Subsurface Defect Types and GPR Response Patterns](assets/figure1_defect_types.png)
![TIGPR Dataset Samples](assets/figure2_dataset_samples.png)
![Data Collection Regions](assets/figure3_regions_map.png)
![VLM Interpretation Workflow](assets/figure5_workflow.png)
![Overall Benchmark Comparison](assets/figure6_benchmark_comparison.png)
![Class-wise Performance Heatmap](assets/figure7_classwise_heatmap.png)
-->

---

## 📜 Citation

```bibtex
@article{baluch2026benchmarking,
  title   = {Benchmarking Vision-Language Models for Training-Free Interpretation of Ground Penetrating Radar B-Scans for Subsurface Damage Assessment in Transportation Infrastructure},
  author  = {Baluch, Khaqan and Nasir, Muhammad Fahad and Yadav, Keerti and Kim, Junggyu and Qaisrani, Saeed Ahmad and Wang, Jianxiu},
  journal = {Under review},
  year    = {2026}
}
```
