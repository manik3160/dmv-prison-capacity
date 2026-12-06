# Undertrial detention and prison capacity in India

Data Mining and Visualization | Manik | IIIT Sonepat

## Sources

Ministry of Home Affairs, Rajya Sabha unstarred question 1174, 13 December 2023, Annexures I–III. https://sansad.in/getFile/annex/262/AU1174.pdf?source=pqars

The CSV and JSON inputs contain transcribed State/UT totals. The join checks duplicates, arithmetic and agreement across tables. Population is cross-checked across annexures. Inmate counts are a snapshot on 31 December 2022.

## Reproduce

From this directory, using Python 3.12:

    python -m pip install -r requirements.txt
    python analysis.py

Open dashboard.svg for the vector chart. Running the script also produces a 300 dpi PNG and joined.csv. output.txt contains the reference console run. The small holdout is an educational benchmark; results describe aggregate jurisdictions.
