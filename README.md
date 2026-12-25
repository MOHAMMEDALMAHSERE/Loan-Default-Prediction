# Loan Default Prediction | Data Mining

## Start the demonstration

Extract the entire ZIP. On Windows, install 64-bit Python 3.11 with the Python Launcher and double-click **Start.bat**. The first run needs internet access to download the packages in requirements.txt. No dataset download, retraining, API key or Jupyter installation is required. Allow the terminal to stay open. Use the local address printed there if the browser does not open. Press Ctrl+C in the terminal to stop.

The Arabic interface accepts 16 inputs. Choose a profile and click **احسب احتمال التعثّر**. The three presets should give about 0.52%, 59.29% and 0.99%, respectively. Enter 15 for a 15% debt-to-income ratio in the interface. In CSV files, enter 0.15 for that same ratio. The interest rate uses percentage points in both.

## Manual setup in Windows PowerShell

Run these commands from the extracted folder containing app.py.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

## Reproduce the experiment

After setup, run any command below in the same folder. On Linux or macOS, create a virtual environment with Python 3.11 or 3.12, install the same requirements and use its python executable.

| PowerShell command | Purpose |
| --- | --- |
| `.\.venv\Scripts\python.exe run.py` | Predict the rows in examples.csv |
| `.\.venv\Scripts\python.exe run.py --csv clients.csv` | Use a CSV with the example columns |
| `.\.venv\Scripts\python.exe run.py --evaluate` | Recreate docs/evaluation.txt with the bundled weights |
| `.\.venv\Scripts\python.exe run.py --train` | Train all five folds on CPU and save loan_model_retrained |
| `.\.venv\Scripts\python.exe run.py --retrained --evaluate` | Evaluate the new weights without overwriting loan_model |

## Files and attribution

- app.py serves the local interface. Start.bat sets up its environment. loan_model contains the fitted joblib pipeline, feature order and threshold. Load only trusted artifacts.
- original/loan_data.csv contains all 255,347 rows. original/model.ipynb preserves the source notebook, including two author-specific Windows paths. Use run.py for portable training and evaluation. It reads the notebook definitions directly, so keep the folder structure and cell order intact.
- docs/Report.pdf explains this run. docs/training_log.txt and docs/evaluation.txt contain the results. docs/Original_Presentation.pdf is the source team's presentation. Its 2.94% example comes from a prior model. The bundled retrained version gives 0.99% for that profile.
- Source notebook, data and presentation from [Ahmed200527/Data-mining-project](https://github.com/Ahmed200527/Data-mining-project). Original team and supervisor are credited in the presentation. The interface, launcher, local retraining and evaluation report accompany this distribution. The original upstream dataset provenance is not specified in the repository.

Educational use only. The operating threshold was tuned on the test split. Its reported performance can be optimistic.
