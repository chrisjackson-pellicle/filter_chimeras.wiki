## Figure 1. 

Schematic showing pre-map filtering steps for stitched and non-stitched sequences, with Captus output shown for these examples. These steps filter out stitched contigs that do not have sufficient information to be accurately mapped to the genome reference, according to the pipeline thresholds. The default thresholds are shown here:

- `--min_seq_length`. Minimum length for a target-capture sequence derived from a single contig to be mapped. Default: 75 bp. 
- `--min_length_percentage`. The minimum percentage of the paralog sequence length retained after filtering contig hits via `--min_seq_length` for mapping and chimera detection to be performed. Default: 0.80.
- `--min_contig_number_percentage`. The minimum percentage of the total number of contig hits remaining for a given paralog after filtering contig hits via `--min_seq_length` for mapping and chimera detection to be performed. Default: 0.80.

---


<img width="1358" height="1358" alt="chimera_flowchart_c" src="https://github.com/user-attachments/assets/d66c90e4-4f15-4b7f-a9f7-641b4b1b2c0f" />
