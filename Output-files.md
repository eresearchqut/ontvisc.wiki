## Preprocessing and host-filtering
Quality check will be performed on the raw fastq file using [NanoPlot](https://github.com/wdecoster/NanoPlot) which it a tool that can be used to produce general quality metrics e.g. quality score distribution, read lengths and other general stats. Two files will be saved under the **nanoplot** folder with the prefix **raw**:
- SampleName_raw_NanoStats.txt  


- SampleName_raw_NanoPlot-report.html displays 6 plots as well as a table of summary statistics
```
Metrics	dataset
number_of_reads	25000
number_of_bases	37884394.0
median_read_length	897.0
mean_read_length	1515.4
read_length_stdev	1466.2
n50	3528.0
mean_qual	13.1
median_qual	13.2
longest_read_(with_Q):1	9871 (11.7)
longest_read_(with_Q):2	9815 (9.8)
longest_read_(with_Q):3	8867 (10.2)
longest_read_(with_Q):4	8816 (13.6)
longest_read_(with_Q):5	8773 (10.4)
highest_Q_read_(with_length):1	27.4 (227)
highest_Q_read_(with_length):2	25.4 (241)
highest_Q_read_(with_length):3	24.4 (298)
highest_Q_read_(with_length):4	24.1 (214)
highest_Q_read_(with_length):5	24.1 (91)
Reads >Q5:	25000 (100.0%) 37.9Mb
Reads >Q7:	24997 (100.0%) 37.9Mb
Reads >Q10:	23391 (93.6%) 35.6Mb
Reads >Q12:	17989 (72.0%) 29.0Mb
Reads >Q15:	3422 (13.7%) 4.5Mb
```

<p align="center"><img src="images/Example_Statistics.png" width="1000"></p>
<p align="center"><img src="images/Example_raw_WeightedHistogramReadlength.png" width="500"></p>
<p align="center"><img src="images/Example_LengthvsQualityScatterPlot.png" width="500"></p>
A preprocessed fastq file will be saved in the **preprocessing** output directory which will minimally have its read names trimmed after the first whitespace, for compatiblity purposes with all downstream tools. This fastq file might be additionally trimmed of adapters and/or filtered based on quality and length (if PoreChopABI and/or Chopper were run).  

After quality/length trimming, a PoreChopABI log will be saved under the **preprocessing/porechop** folder.  

After adapter trimming, a Chopper log file will be saved under the **preprocessing/chopper** folder.  

A second quality check will be performed on the processsed fastq file and 8 htm files will be saved under the **nanoplot** folder with the prefix **filtered**.

A QC report called **run_qc_report_YYYYMMDD-HHMMSS.txt** will be saved under the **qc_report** folder if the adapter trimming, the quality filtering or the host filtering options have been run.


| Sample| raw_reads | quality_filtered_reads | host_filtered_reads | percent_quality_filtered | percent_host_filtered | 
| --- | --- | --- | --- | --- | --- |
| MT010 | 315868 | 315081 | 200632 | 99.75 | 63.52 |


## Results folder structure
```
results
├── MT001
│   ├── host_filtering
│   │   ├── MT001_unaligned.fastq.gz
│   │   └── MT001_unaligned_reads_count.txt
│   ├── nanoplot
│   │   ├── MT001_filtered_LengthvsQualityScatterPlot_dot.html
│   │   ├── MT001_filtered_NanoPlot-report.html
│   │   ├── MT001_filtered_NanoStats.txt
│   │   ├── MT001_filtered_Non_weightedHistogramReadlength.html
│   │   ├── MT001_filtered_Non_weightedLogTransformed_HistogramReadlength.html
│   │   ├── MT001_filtered_WeightedHistogramReadlength.html
│   │   ├── MT001_filtered_WeightedLogTransformed_HistogramReadlength.html
│   │   ├── MT001_filtered_Yield_By_Length.html
│   │   ├── MT001_raw_LengthvsQualityScatterPlot_dot.html
│   │   ├── MT001_raw_NanoPlot-report.html
│   │   ├── MT001_raw_NanoStats.txt
│   │   ├── MT001_raw_Non_weightedHistogramReadlength.html
│   │   ├── MT001_raw_Non_weightedLogTransformed_HistogramReadlength.html
│   │   ├── MT001_raw_WeightedHistogramReadlength.html
│   │   ├── MT001_raw_WeightedLogTransformed_HistogramReadlength.html
│   │   └── MT001_raw_Yield_By_Length.html
│   ├── preprocessing
│   │   ├── MT001_preprocessed.fastq.gz
│   │   └── porechop
│   │       └── MT001_porechop.log
│   ├── assembly
│   │   ├── blastn
│   │   │   ├── MT001_assembly_blastn_top_hits.txt
│   │   │   ├── MT001_assembly_blastn_top_viral_hits.txt
│   │   │   ├── MT001_assembly_blastn_top_viral_spp_hits.txt
│   │   │   ├── MT001_assembly_queryid_list_with_viral_match.txt
│   │   │   └── MT001_assembly_viral_spp_abundance.txt
│   │   ├── canu
│   │   │   ├── MT001_canu_assembly.fasta
│   │   │   ├── MT001_canu.fastq
│   │   │   └── MT001.canu.log
│   │   ├── MT001_canu_assembly_filtered.fa
│   │   └── MT001_cutadapt.log
│   └── read_classification
│       ├── bracken
│       │   ├── MT001_bracken_report.txt
│       │   ├── MT001_bracken_report_viral_filtered.txt
│       │   └── MT001_bracken_report_viral.txt
│       ├── homology_search
│       │   ├── MT001_read_classification_blastn_top_hits.txt
│       │   ├── MT001_read_classification_blastn_top_viral_hits.txt
│       │   ├── MT001_read_classification_blastn_top_viral_spp_hits.txt
│       │   ├── MT001_read_classification_queryid_list_with_viral_match.txt
│       │   └── MT001_read_classification_viral_spp_abundance.txt
│       ├── kaiju
│       │   ├── MT001_kaiju.krona
│       │   ├── MT001_kaiju_name.tsv
│       │   ├── MT001_kaiju_summary.tsv
│       │   ├── MT001_kaiju_summary_viral_filtered.tsv
│       │   └── MT001_kaiju_summary_viral.tsv
│       ├── kraken
│       │   ├── MT001.kraken2
│       │   ├── MT001_kraken_report.txt
│       │   └── MT001_seq_ids.txt
│       └── krona
│           └── MT001_krona.html
└── qc_report
    └── run_qc_report_20231009-114823.txt
```