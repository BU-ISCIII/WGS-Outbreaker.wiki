WGS-outbreaker uses a reference-based mapping approach for several of its steps:

* Strain identification: for strain identification KmerFinder is used. This software needs a kmer reference database with kmers of all existent bacteria. Information of how to generate the kmer reference is in the software [download page](https://bitbucket.org/genomicepidemiology/kmerdb)

* Strain Characterization: this step requires three types of references:
   1. Resistance determination: you can use ARGannot or ResFinder fasta with all the known resistance genes.
   2. Virulence factos: you can use any fasta file with virulence factors of your interest.
   3. in Silico MLST: you can download the MLST schema and alleles from pubMLST for your bacteria of interes.

* Mapping: in order to perform the mapping step you will need to download the reference determined in the strain identification step and build bwa index.