# NCBI BLAST+ server

NCBI BLAST+ is used to evaluate specificity scores for candidates. If BLAST is not installed, specificity will not be evaluated.

BLAST is a Registered Trademark of the National Library of Medicine.

## BLAST installation

Full download and installation instructions for NCBI BLAST can be found on NCBI's website: https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download.

On Windows, this can be installed using an NCBI-provided package. On Linux distributions such as Ubuntu and Debian, the `ncbi-blast+` package in core repositories can be installed.

`blastdbcmd`, `megablast` and `blastn-short` executables must be available in the application `PATH` accessible from the Ribosoft server. Ribosoft has been tested with BLAST 2.6.0 and up.

## BLAST configuration

See the [`Blast` sub-section in the application settings](https://github.com/t-vaudry/ribosoft/wiki/Configuration-parameters#configuring-options) for configuration information. It is important to define a valid database path with permissions readable from the user/group the application server is running as. No write access is required.

## Installing databases

BLAST nucleotide databases are installed under the database root path configured in the application settings. The directory structure does not matter, as Ribosoft will scan for all available databases. However, databases must be created with a specific title formatted with metadata tags to be usable. Database titles are set using the `-title` argument in `makeblastdb`.

The title format contains the following information in `[key=value]` tags:

- `assembly_accession`: an accession ID for the assembly. This is used for creating links to the NCBI assembly browser, eg. https://www.ncbi.nlm.nih.gov/assembly/GCF_000001635.26.
- `asm_name`: a friendly name for this assembly.
- `taxid`: the taxonomy ID for the specific taxon this genome is for.
- `species_taxid`: the taxonomy ID for the species this taxon is in. Can be the same as `taxid`.
- `organism_name`: a friendly name for the organism or species.
- `type`: the database nucleotide type, usually `rna` or `genomic`.

Example: `[assembly_accession=GCF_000001635.26][asm_name=GRCm38.p6][taxid=10090][species_taxid=10090][organism_name=Mus musculus][type=genomic]`

RefSeq genomic assemblies for various organisms can be found on the NCBI FTP server at ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/. A master list of assemblies to aid database creation can be found [here](ftp://ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt).

## Listing available databases

Database installation may be validated with `blastdbcmd -list <database path> -recursive -list_outfmt '%f %t'`

```
/blastdb/GPIPE/10090/GCF_000001635.26_GRCm38.p6/genomic	[assembly_accession=GCF_000001635.26][asm_name=GRCm38.p6][taxid=10090][species_taxid=10090][organism_name=Mus musculus][type=genomic]
/blastdb/GPIPE/10090/GCF_000001635.26_GRCm38.p6/rna	[assembly_accession=GCF_000001635.26][asm_name=GRCm38.p6][taxid=10090][species_taxid=10090][organism_name=Mus musculus][type=rna]
```

## Scanning for databases

Navigate to the Assemblies (/Assemblies) page on Ribosoft. Click on the Rescan page. This queues a job on the `blast` queue, and populate the application database with available nucleotide databases. Databases are grouped by taxonomy ID, and a BLAST query will run against all databases available for that taxid.