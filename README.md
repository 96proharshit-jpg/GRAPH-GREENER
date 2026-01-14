# Graph Greener

This script helps you fill your GitHub contribution graph with green squares by generating backdated commits.

## Usage

1.  **Install Python**: Ensure you have Python installed on your system.
2.  **Configuration**: Open `graph_greener.py` and adjust the configuration variables at the top:
    *   `START_DAYS_AGO`: How far back to start the history.
    *   `MAX_COMMITS_PER_DAY`: Max intensity of green for a day.
    *   `FREQUENCY`: How often you want to commit (to simulate realistic breaks).
3.  **Run the script**:
    ```bash
    python graph_greener.py
    ```
4.  **Push to GitHub**:
    *   Create a NEW repository on GitHub (do not initialize with README/license).
    *   Run the commands output by the script to push your changes.

## Warning

This script is for educational and aesthetic purposes. Using it to artificially inflate your contribution stats is generally frowned upon in the professional community if misrepresented.
