## metalign.py

### Usage:

```python3 metalign.py <reads> <data> {optional arguments}```

### Example:

```python3 metalign.py ../my_reads.fq data/ --output ../abundances.tsv```

### Required positional arguments:

  reads: Path to reads file. 

  data: Path to data/ directory within the Metalign repository.



### Optional arguments:

  -h, --help: show a help message with argument descriptions and exit.

  --cutoff: CMash cutoff value. Keep a reference genome in the subset database if a certain percent of k-mers in the reference genome are predicted to also be in the reads. Default is 1/(log10(reads file bytes)**2). A reasonable value could be anywhere from 0.0 to 0.1, depending on one's needs.

  --db_dir: Directory with all organism files in the full database. Default is organism_files/ within the directory provided by the "data" positional argument. Generally, do not change this.
  
  --dbinfo_in: Location of db_info file. Default is db_info.txt within the directory provided by the "data" positional argument. Generally, do not change this.

  --input_type:  Type of input file (fastq/fasta). Default: try to automatically determine based on file name extension.

  --keep_temp_files: Keep intermediate KMC files instead of deleting after this script finishes. Mostly included for debugging purposes.

  --length_normalize: Normalize abundances by genome length. For example, if organisms A and B are each hit by an equal amount of reads, but organism A's genome is three times longer, the output abundances when using this flag will be "A 25.0" and "B 75.0" instead of "A 50.0" and "B 50.0".

  --low_mem: Run in low memory mode. More specifically, the abundances of multi-aligned reads are assigned based on global counts of multi-aligned hits to each genome, rather than considering the specific group of genomes each individual read aligns to.

  --min_abundance: Minimum abundance for a taxa to be included in the results. Default is 0.0001. Organisms with lower abundances will be removed from results.

  --no_quantify_unmapped: Do not factor in unmapped reads in abundance estimation. For instance, if 20% of reads are unmapped and the other 80% all map to bacteria, using this flag results in "Bacteria 100.0" instead of "Bacteria 80.0".

  --output: Name of output abundances file. Default: abundances.tsv

  --pct_id: Only count read alignments in which this percent of the read's bases aligned successfully to the genome. Default is 0.5 (50%).

  --precise: Run in "precise" mode. Overwrites --read_cutoff and --min_abundance to 100 and 0.1, respectively.

  --rank_renormalize: Renormalize abundances to 100 percent at each rank, for instance if an organism has a species but not genus label.

  --read_cutoff: Number of uniquely-aligned reads (reads only aligned successfully to one genome) to count an organism as present.

  --sampleID: Sample ID for output. Defaults to input file name(s). This is just for your own record-keeping purposes or for benchmarking. For more details, see the CAMI format specifications.

  --sensitive: Run in "sensitive" mode. Overwrites --cutoff value to 0.0.

  --strain_level: Use this flag to profile strains (off by default). If this is not used, one strain from each species that meets the --cutoff threshold is included in the subset DB. 

  --temp_dir: Directory to write temporary files to.

  --threads: How many compute threads for Minimap2 to use. Default: 4. An additional I/O thread is also used.

  --verbose: Print verbose output. This will print progress updates on the profiling, e.g. "X lines have been processed".




## map_and_profile.py

### Usage:

```python3 map_and_profile.py <infiles> <data> {optional arguments}```

### Example:

```python3 map_and_profile.py ../my_reads.fq data/ --output ../abundances.tsv```

### Required positional arguments:

  infiles: sam or reads file(s) (space-delimited if multiple). Analogous to the "reads" positional argument for metalign.py, except here you have the additional option of instead passing in a .sam file containing already-computed read alignments.

  data: Path to data/ directory within the Metalign repository.



### Optional arguments:

  -h, --help: show a help message with argument descriptions and exit.

  --db: Path to database from select_db.py. Required if read files given for the "infiles" positional argument.

  --dbinfo DBINFO: Location of db_info file. Default is db_info.txt within the directory provided by the "data" positional argument. Generally, do not change this. Analogous to --dbinfo_in in metalign.py.

  --input_type:  Type of input file (fastq/fasta/sam). Default: try to automatically determine based on file name extension.

  --length_normalize: Normalize abundances by genome length. For example, if organisms A and B are each hit by an equal amount of reads, but organism A's genome is three times longer, the output abundances when using this flag will be "A 25.0" and "B 75.0" instead of "A 50.0" and "B 50.0".

  --low_mem: Run in low memory mode. More specifically, the abundances of multi-aligned reads are assigned based on global counts of multi-aligned hits to each genome, rather than considering the specific group of genomes each individual read aligns to.

  --min_abundance: Minimum abundance for a taxa to be included in the results. Default is 0.0001. Organisms with lower abundances will be removed from results.

  --rank_renormalize: Renormalize abundances to 100 percent at each rank, for instance if an organism has a species but not genus label.

  --output: Name of output abundances file. Default: abundances.tsv

  --pct_id: Only count read alignments in which this percent of the read's bases aligned successfully to the genome. Default is 0.5 (50%).

  --no_quantify_unmapped: Do not factor in unmapped reads in abundance estimation. For instance, if 20% of reads are unmapped and the other 80% all map to bacteria, using this flag results in "Bacteria 100.0" instead of "Bacteria 80.0".

  --read_cutoff: Number of uniquely-aligned reads (reads only aligned successfully to one genome) to count an organism as present.

  --sampleID: Sample ID for output. Defaults to input file name(s). This is just for your own record-keeping purposes or for benchmarking. For more details, see the CAMI format specifications.

  --threads: How many compute threads for Minimap2 to use. Default: 4. An additional I/O thread is also used.

  --verbose: Print verbose output. This will print progress updates on the profiling, e.g. "X lines have been processed".




## select_db.py

### Usage:

```python3 select_db.py <reads> <data> {optional arguments}```

### Example:

```python3 select_db.py ../my_reads.fq data/ --cmash_results ../cmash_db.fna --dbinfo_out ../subset_dbinfo.txt```

### Required positional arguments:

  reads: Path to reads file. 

  data: Path to data/ directory within the Metalign repository.

### Optional arguments:

  -h, --help: show a help message with argument descriptions and exit.

  --cmash_results: Can specify location of CMash results if they were previously computed. Mostly useful for debugging.

  --db: Path to where to write the output subset database. Default is "cmashed_db.fna" within the directory provided by the "data" positional argument.

  --cutoff: CMash cutoff value. Keep a reference genome in the subset database if a certain percent of k-mers in the reference genome are predicted to also be in the reads. Default is 1/(log10(reads file bytes)**2). A reasonable value could be anywhere from 0.0 to 0.1, depending on one's needs.

  --db_dir: Directory with all organism files in the full database. Default is organism_files/ within the directory provided by the "data" positional argument. Generally, do not change this.
  
  --dbinfo_in: Location of db_info file. Default is db_info.txt within the directory provided by the "data" positional argument. Generally, do not change this.

  --dbinfo_out: In addition to the subset database, this script also creates a subset of the db_info.txt file; this flag can be used to control where that file is written. The default is subset_db_info.txt within the directory given by the "data" positional argument.

  --input_type:  Type of input file (fastq/fasta). Default: try to automatically determine based on file name extension.

  --keep_temp_files: Keep intermediate KMC files instead of deleting after this script finishes. Mostly included for debugging purposes.

  --strain_level: Use this flag to profile strains (off by default). If this is not used, one strain from each species that meets the --cutoff threshold is included in the subset DB. 

  --temp_dir: Directory to write temporary files to.
