## Figure 1. 

Schematic showing pre-map filtering steps for stitched and non-stitched sequences, with Captus output shown for these examples. These steps filter out stitched contigs that do not have sufficient information to be accurately mapped to the genome reference, according to the pipeline thresholds. The default thresholds are shown here:

- `--min_seq_length`. Minimum length required for a constituent sequence from a stitched target-capture sequence to be mapped. Default: 75 bp. 
- `--min_length_percentage`. The minimum percentage of a given stitched target-capture sequence's total length that needs to be retained after filtering its constituent sequences via `--min_seq_length`. If less than this percentage remains after filtering, no mapping and chimera detection will be performed. Default: 0.80.
- `--min_sequence_number_percentage`. The minimum percentage of the total number of constituent sequences that need to be retained for a given stitched target-capture sequence after filtering its constituent sequences via `--min_seq_length`. If less than this percentage remains after filtering, no mapping and chimera detection will be performed. Default: 0.80.

---


<img width="1358" height="1358" alt="chimera_flowchart_c" src="https://github.com/user-attachments/assets/d66c90e4-4f15-4b7f-a9f7-641b4b1b2c0f" />
