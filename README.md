# GE2340 Group 26 · Lost-and-Found Image/Text Matcher

CityUHK campus matcher for lost and found reports. The app ranks candidate pairs with a 50/50 hybrid score: CLIP ViT-B/32 visual similarity fused with place and time, averaged with a logistic pair matcher using category, colour, place, and time. The pair matcher was trained using frozen MobileNetV3-Small features and CNN-predicted attributes.

The web app stores records locally in `app/data/`. On its first run, it imports the held-out test gallery and synthetic test queries as clearly labelled demo records (298 found items and 149 lost reports). New uploads are saved in the same database and ranked with the trained matcher; uploads do not retrain the model.

In the live app, lost reporters enter category and colour and may add a photo. Found-item reporters upload a required photo; CLIP predicts its category and image analysis estimates its dominant colour. The app averages the fused CLIP score and logistic pair-match score at 50% each, then shows the five highest-scoring records. Uploads do not retrain the models. The held-out synthetic results are grouped by task in `train_model.ipynb` and `artifacts/metrics.json`:

- **CNN label classification (test, 149 photos):** category accuracy 96.6%; colour accuracy 53.0%.
- **Lost report → found item (test, 149 queries against 298 photos):** CLIP visual-only Recall@5 13.4%; CLIP + place/time 88.6%; CNN + logistic regression 94.0%; 50/50 hybrid 96.6%. Random baseline is 1.7%; true-category-and-colour oracle is 98.7%.
- **Found photo → lost report (website direction, test, 149 pairs):** CLIP + place/time Recall@5 96.0%; CNN + logistic regression 99.3%; 50/50 hybrid 99.3%. Hybrid MRR is 0.800, versus 0.757 for CNN and 0.770 for CLIP.

Place and time are simulated, so these offline scores are not live campus accuracy. See `artifacts/figures/recall_at_5.png`, `artifacts/figures/recall_at_5_found_to_lost.png`, and `artifacts/figures/recall_by_category.png` for plots.


## Run the demo

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app/server.py
```

On macOS, double-click `Open Web App Mac.command`; it creates `.venv` and installs missing dependencies the first time. On Windows, you can double-click `Open Web App Windows.bat`.

Open http://127.0.0.1:8765

- **Report a lost item** — save a report and rank it against found items people have uploaded
- **Report a found item** — a photo is required; the matcher looks for a matching lost report
- **Database** — browse every live record; delete requires the admin password `12345678`



## Retrain and slides

Evaluation artifacts in `artifacts/` are included so the app can start without retraining. To rebuild them from local training photos:

```bash
python -m src.pipeline
python -m src.make_results_pptx
```

