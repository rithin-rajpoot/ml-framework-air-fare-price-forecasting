# Airfare Price Prediction Using Machine Learning

This project predicts airline ticket prices from travel details using multiple machine learning regression algorithms.

## Project Structure

- `Main.py` - Tkinter GUI application to upload, preprocess, train, and compare models.
- `test.py` - Script-based experiment for training and evaluating a model.
- `run.bat` - Windows batch script to run the main GUI (`py -3.7 Main.py`).
- `Dataset/Airline_dataset.csv` - Input dataset.

## Algorithms Included

- MLP Regressor
- ELM Regressor
- Random Forest Regressor
- Decision Tree Regressor
- Bagging Regressor
- Polynomial SVM (SVR)
- Linear SVM (SVR)
- Linear Regression

## Requirements

- Python 3.7+ (project currently configured to run with Python 3.7 in `run.bat`)
- pip

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn sklearn-extensions
```

## How To Run

### Option 1: Windows batch file

```bat
run.bat
```

### Option 2: Run directly

```bash
python Main.py
```

## Usage (GUI)

1. Click **Upload Airfare Prices Dataset** and choose `Dataset/Airline_dataset.csv`.
2. Click **Preprocess Dataset**.
3. Run one or more algorithms.
4. Click **Accuracy Comparison Graph** to compare model scores.

## Notes

- The app currently reads the first 200 rows of the dataset for faster experimentation.
- Categorical columns are label-encoded and features are MinMax scaled before training.

## Future Improvements

- Add `requirements.txt` for reproducible dependency setup.
- Save trained models and predictions.
- Add evaluation metrics such as MAE and RMSE for all algorithms.
