![ModelLab animated banner](assets/model-lab-banner.svg)

# ModelLab | Predictive Modeling

A browser-based machine learning playground for exploring datasets, training simple predictive models, and evaluating their results. Built with plain HTML, CSS, and JavaScript, with no package installation or external ML libraries required.

> 🚀 **[LAUNCH THE LIVE APPLICATION → https://ruhioki.github.io/Predictive-Modeling-ML/](https://ruhioki.github.io/Predictive-Modeling-ML/)**
>
> 🔗 **[View source code](https://github.com/ruhioki/Predictive-Modeling-ML)**

## Features

- Import your own CSV file or load the built-in sample dataset.
- Preview and choose a target column.
- Train a regression model using standardized features and gradient descent.
- Train a classification model using k-nearest neighbors (KNN).
- Adjust the test split and review model metrics.
- Inspect a visual actual-versus-predicted chart after training.
- Run quick data-quality checks for empty cells and duplicate rows.
- Export held-out evaluation results as a CSV file.
- Compare actual and predicted values in a results table.
- Enter feature values to try a prediction.
- Keep dataset processing in your browser.

## Getting started

1. Open the live demo, or download/clone this repository.
2. Open `index.html` in a modern browser.
3. Load the sample dataset or import a CSV.
4. Review the data-quality summary and choose the target column and model options.
5. Train the model, inspect the metrics and chart, and export the evaluation CSV if needed.

No build step or dependency installation is required.

## Deployment with GitHub Pages

This repository uses GitHub Actions to publish the static website when changes are pushed to `main`.

1. Open **Settings → Pages** in the repository.
2. Set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and check the latest **Deploy ModelLab to GitHub Pages** run.
4. Once the run succeeds, visit the live demo link above.

## Project structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy-pages.yml
├── assets/
│   └── model-lab-banner.svg
├── index.html
└── README.md
```

## Notes and limitations

- This is an educational demo, not a replacement for a production ML framework.
- Model quality depends on the dataset and selected target.
- The app runs client-side; your CSV is processed in the browser rather than uploaded to a project server.
- Avoid uploading sensitive or confidential data to any browser-based tool unless you have reviewed its code and are comfortable with its handling.

## Tech stack

HTML · CSS · JavaScript · Canvas/SVG

## License

No license has been added yet. Until a license is chosen, reuse and redistribution are not automatically granted.
