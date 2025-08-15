## Relative Rotation Graphs (RRG) — Streamlit App

Analyze sector/stock performance relative to a benchmark using a Relative Rotation Graph (RRG). The app fetches data from Yahoo Finance, computes RS-Ratio and RS-Momentum, and renders an interactive Plotly chart in Streamlit.

### Overview
- **Main file**: `RRG.py`
- **What it does**:
  - Fetches historical prices for a benchmark and one or more sectors/stocks
  - Computes Relative Strength (vs. benchmark), JdK RS-Ratio, and JdK RS-Momentum
  - Plots an interactive RRG with quadrants (Leading, Weakening, Lagging, Improving)
  - Optionally shows “tails” (trajectory lines/curves) for recent movement
  - Displays a summary table of latest RS-Ratio, RS-Momentum, and quadrant

### Setup
1. Install Python (3.9+ recommended).
2. Create and activate a virtual environment (optional but recommended):
```bash
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```
3. Install dependencies:
```bash
pip install streamlit yfinance pandas numpy plotly scipy
```

### Usage
Run the Streamlit app from the project root (the directory containing `RRG.py`):
```bash
streamlit run RRG.py
```

In the UI:
- **Benchmark Symbol**: e.g., `^NSEI` (default)
- **Analysis Period (days)**: total lookback window (e.g., 90)
- **Tail Length (days)**: number of recent points for the trail
- **Symbols**: one per line (indices or tickers as on Yahoo Finance)
- **Show Tail**: toggle trajectory lines/curves
- Click **Run Analysis** to fetch data and render outputs

### Customization
- **Default symbols**: Edit the list near the top of the right column in `main()` where `default_sectors` is defined in `RRG.py`.
- **Smoothing** for tails: The plot call is made here in `RRG.py`:
```python
fig = create_rrg_plot(
    results,
    tail_length,
    enable_smoothing=True,
    smoothing_method="Moving Average",  # Options: "Moving Average", "Exponential", "Spline"
    smoothing_window=3,
    show_tail=show_tail,
)
```
  - Change `smoothing_method` to `"Exponential"` or `"Spline"`
  - Adjust `smoothing_window` to increase/decrease smoothing
  - Set `enable_smoothing=False` to draw raw tails
- **Tail appearance**: Line width/color uses Plotly defaults per symbol; modify inside `create_rrg_plot()` under the `if show_tail:` trace to customize.
- **Quadrant labels/colors**: Edit shapes and annotations in `create_rrg_plot()`.

### Outputs
- **Interactive RRG plot**: RS-Ratio (x) vs RS-Momentum (y), quadrant shading, and current-position markers. If “Show Tail” is enabled, a line/curve shows recent trajectory.
- **Summary table**: Latest RS-Ratio, RS-Momentum, and quadrant per symbol.
- **Help expander**: Quick guide on reading the RRG.

### Troubleshooting
- **No lines when “Show Tail” is checked**:
  - Ensure you are on the version where `create_rrg_plot` is called with named parameters including `show_tail=show_tail` in `RRG.py`.
  - Tails require at least 2 valid points; increase Tail Length or Analysis Period if needed.
- **“No valid data to plot”**:
  - Some symbols may fail or have insufficient data; try a longer Analysis Period.
  - Check your tickers as they must match Yahoo Finance symbols (e.g., use `.NS` for NSE stocks like `INFY.NS`).
- **Data fetch failures / timeouts**:
  - Yahoo Finance can rate-limit; reduce the number of symbols and retry.
  - Check network connectivity or try later.
- **SciPy install issues (Windows)**:
  - Upgrade pip and wheel, then reinstall: `python -m pip install --upgrade pip wheel` followed by the dependency install command above.
- **Plot not showing in browser**:
  - Streamlit opens a local server; check the terminal for the URL and open it in your browser.
  - If a corporate proxy is in place, try a different network or configure proxy settings.

### Notes
- Benchmark and sector series are automatically aligned and cleaned with `dropna()` before calculations.
- RS-Ratio is normalized around 100; RS-Momentum around 0.

### License
This project is provided as-is for educational/analysis purposes. Add a license if needed.


