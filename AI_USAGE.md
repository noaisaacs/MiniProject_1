# AI Usage Documentation

## 1. AI Tools Used
- Google Gemini

## 2. Tasks Delegated to AI
- Assisting with Python simulation structure and plotting code (Matplotlib) for Q1.
- Assisting with data cleaning logic, visualization formatting, and structuring the EDA workflow for Q2.
- Reviewing submission structure, repository organization, and English phrasing.

## 3. Examples of Important AI-Generated Code or Suggestions
- **Q1 (`validate_spike_times` and `isis_to_spike_times`)**: Structuring spike generation via cumulative sums of ISIs and adding assertion-based validation checks.
- **Q2 (`extract_storage_type`)**: Writing a parsing function to split dual-drive entries (`+`), remove capacity tokens, and remove duplicate storage types.
- **Q2 (Log-IQR validation)**: Adding a log-transformed IQR check to verify the lower outlier bound on skewed price data.

## 4. How Results Were Verified
- **Q1**: Ran explicit `assert` checks for temporal scaling (5s vs. 10s), statistical properties (CV and range separation), edge cases (`duration=0`, `duration=0.01`), and seed reproducibility.
- **Q2**: Verified cleaning transformations using `assert` checks for missing/empty values, a full `OpSys` cross-tabulation, manual inspection of all 39 unique `Memory -> Storage type` mappings, and regex checks to ensure no digits leaked into `Storage type`.
- Executed both notebooks from start to finish (`Restart & Run All`) in VS Code and checked all saved figures in `figures/`.

## 5. Example of Challenging, Modifying, or Independently Verifying an AI Suggestion
- In **Q2 (Section D)**, the standard linear IQR method produced a negative lower bound (-€722.25), which is not physically meaningful for laptop prices. Rather than accepting this blindly, we verified the lower tail independently using a **Log-IQR** transformation (yielding a positive lower bound of €158.10 and confirming 0 low-price outliers).
- In **Q1**, we tuned the bursting neuron parameters so all three neuron models shared a comparable mean firing rate (~10 Hz), ensuring a fair test of whether mean firing rate alone can distinguish firing patterns.