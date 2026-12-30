# Three-model comparison on 85 photos (30 December 2026)

Data: 85 phone photos of 17 yams (10 healthy, 7 rotten), 5 per yam, from photos/yamjpg on this branch. Every model was tested only on yams it had never seen: 5 testing rounds split by yam, repeated with seeds 1 to 5, so each score pools 425 test photos. Segment Anything outlined all 85 photos; 5 masks were redone with extra clicks and none was dropped.

## Scores (95% confidence interval from resampling yams)

| Score | Model 1 (from scratch) | Model 2 (MobileNetV2) | Model 3 (background removed) | Model 3a (cropped, background kept) |
| --- | --- | --- | --- | --- |
| Accuracy | 62% (50% to 73%) | 74% (64% to 84%) | 65% (54% to 76%) | 65% (51% to 79%) |
| Precision (rotten) | 54% (41% to 69%) | 69% (56% to 85%) | 57% (45% to 68%) | 56% (43% to 74%) |
| Recall (rotten) | 57% (42% to 73%) | 69% (55% to 82%) | 64% (43% to 83%) | 69% (51% to 86%) |
| Specificity (healthy) | 66% (48% to 81%) | 78% (64% to 91%) | 66% (54% to 77%) | 62% (42% to 83%) |
| Matthews correlation coefficient | 0.22 (0.00 to 0.45) | 0.47 (0.27 to 0.67) | 0.30 (0.06 to 0.52) | 0.30 (0.05 to 0.58) |
| Yam-level accuracy | 62% (49% to 75%) | 85% (74% to 94%) | 73% (55% to 89%) | 66% (46% to 86%) |

## Main findings

- Model 2 is the best model and matches the 6 December pilot (74%).
- Model 2 beat Model 1 in all 5 seeds; the yam-level gap (22 points) is clear.
- Model 3 was clearly worse than Model 2 (9 points lower accuracy). By the decision rule fixed before the run, Model 2 stays the choice.
- Model 3a scored the same as Model 3, so the loss comes from cropping and resizing the yam, not from removing the background.
- Grad-CAM: 59% of Model 2's attention falls on the yam (which covers 43% of the photo); only 35% of Model 1's.
- Healthy yams H05 to H08 were photographed on a patterned cloth that no rotten yam was photographed on, and every model found them easier. New photos must put healthy and rotten yams on the same backgrounds.

## Files

- results_model1.csv to results_model3a.csv: each seed's scores and each yam's photos called correctly (out of 5).
- comparison_metrics.csv, comparison_confusion.csv, comparison_differences.csv, comparison_per_yam.csv: written by compare_models.py.
- attention_all_85.csv: share of Grad-CAM attention on the yam, per photo, Models 1 and 2.

The Word report with charts and heat maps (Full_comparison_85_photos.docx) is kept by Francis Martinson.
