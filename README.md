# RealEstateAnalysis

RealEstateAnalysis is a small web app for exploring home prices in Bengaluru. Pick a neighborhood to see what kinds of homes are in the dataset, then enter a home's size, bathrooms, and bedrooms to compare what a similar home might cost in three neighborhoods.

The app uses the housing records included in this repository. Its estimates are based on patterns in those records. They do not reflect live listings or current market values.

## Run it on Windows

Install [Git for Windows](https://git-scm.com/download/win) and [64-bit Python 3.10](https://www.python.org/downloads/windows/). The project pins older package versions, so use Python 3.10 for the commands below. In PowerShell, run:

```powershell
git clone https://github.com/panda54566/RealEstateAnalysis.git
cd RealEstateAnalysis
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app1.py
```

If you already cloned the repo, open PowerShell in the folder containing `app1.py` and start at the `py -3.10` line. The `.venv` folder keeps this project's Python packages separate from your other projects.

Streamlit should open the app in your browser at [http://localhost:8501](http://localhost:8501). If that port is busy, use the **Local URL** PowerShell prints. Press **Ctrl+C** in PowerShell to stop the app. To start it again later, run the last command from the project folder.

## Try it with an example

1. Select **Main Page** in the sidebar. Enter `Whitefield` in **Enter the location** to see the bedroom counts and the average price per square foot by bedroom count for that neighborhood.
2. Enter **1200** square feet, **2** bathrooms, and **2** bedrooms. Enter `Electronic City` and `Indira Nagar` in the two comparison fields.
3. Scroll to the bar chart to compare the estimated price of that same home in all three neighborhoods. Prices are in **lakhs of rupees**. A value of **80** means **₹80 lakh**. Enter neighborhood names exactly as they appear in the dataset, including capitalization and spaces. Fill in all three location fields for a meaningful comparison.
4. Select **Visualization** in the sidebar to browse the original housing data. That page also tries to load an external Tableau dashboard, which depends on the dashboard still being available.

## What’s in the repository?

| File | What it does |
| --- | --- |
| `app1.py` | Runs the Streamlit app, draws the charts, and trains the price prediction model. |
| `requirements.txt` | Lists the Python packages and versions used by the project. |
| `Bengaluru_House_Data.csv` | Contains 13,320 original housing records shown on the Visualization page. |
| `visualization.csv` | Contains 8,231 prepared records used for the neighborhood charts. |
| `modeldataset.csv` | Contains 8,231 prepared records used to train the price model. |

The price model, called **linear regression**, learns a formula from the prepared records. It uses the home's area, number of bathrooms and bedrooms, and neighborhood to estimate the price. It trains when the app runs, so there’s no separate training command or model file to download.

## If something goes wrong

- **Python 3.10 was not found.** Run `py -0p` to see which Python versions are installed, then install 64-bit Python 3.10 if it’s missing.
- **A CSV file was not found.** Run Streamlit from the folder containing `app1.py` and all three CSV files. The app looks for them in the current folder.
- **The charts are empty or a price comparison looks wrong.** Check all three location fields for exact matches. An unknown name can produce an empty neighborhood chart or a generic estimate that does not account for the neighborhood.
