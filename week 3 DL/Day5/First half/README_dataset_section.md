## Dataset
- Source: synthetic, generated from templates with random openers/closers/urgency phrases (see notebook, Task 1)
- Rows: 925 (after removing 75 duplicates from 1000 raw tickets)
- Columns: text, category, priority
- Category counts: {'general': 196, 'shipping': 190, 'account': 181, 'technical': 180, 'billing': 178}
- Priority counts: {'medium': 402, 'high': 268, 'low': 255}
- Cleaning: lowercase, trim whitespace, deduplicate on text
- Split: 70/15/15, stratified on category+priority, random_state=42 (train/val/test = 647/139/139 rows)
- Notes: synthetic data is cleaner and more repetitive than real tickets, so scores will look optimistic; priority labels are noisier than category labels.

# Ticket Classification Project

## Project Overview
Brief description of your project.

## Dataset
This project uses a ticket classification dataset
to predict ticket category and priority.

## Model Performance

| Label | Model | Accuracy | Macro F1 |
|---|---|---:|---:|
| Category | Word TF-IDF | 1.000 | 1.000 |
| Category | Word + Char TF-IDF | 0.964 | 0.964 |
| Priority | Word TF-IDF | 0.770 | 0.761 |
| Priority | Word + Char TF-IDF | 0.770 | 0.761 |

## Top 10 Errors
Add your actual top 10 misclassified examples here.


