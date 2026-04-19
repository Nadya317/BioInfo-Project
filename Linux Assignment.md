# BioInfo-Project
## Unix Command Line Assignment
1) Tell us a bit about the organism.
- The organism I selected for this analysis is the Delphinapterus leucas, more commonly known as the Beluga whale. Beluga whales are commonly found in the Arctic Ocean and mainly inhabit shallow waters.
2) How many sequence regions (chromosomes) does the file contain? Does that match with the expectation for this organism?
  - Command: cat Delphinapterus_leucas.ASM228892v3.115.gff3 | grep "##sequence-" | wc -l
  - 5909 sequence regions

3) How many features does the file contain?
  - Command: cat Delphinapterus_leucas.ASM228892v3.115.gff3 | grep -v '#' | wc -l
  - 1134659 features

4) How many genes are listed for this organism?
   - Command: cat Delphinapterus_leucas.ASM228892v3.115.gff3 | grep -P "\tgene\t" | wc -l
   - 19091 genes

5) Is there a feature type that you may have not heard about before? What is the feature and how is it defined? (If there is no such feature, pick a common feature.)
  - Command: Delphinapterus_leucas.ASM228892v3.115.gff3 | grep -v "#" | cut -f3 | sort | uniq
  - I have never heard of pseudogene. After searching, a pseudogene is a nonfunctional DNA sequence that resembles functional genes but have various mutations.

6) What are the top-ten most annotated feature types (column 3) across the genome?
   - Command: cat Delphinapterus_leucas.ASM228892v3.115.gff3 | grep -v "#" | cut -f3 | sort | uniq -c | sort -nr | head -10
   -  391226 exon
   -  378029 CDS
   -   269048 biological_region
   -   30971 mRNA
   -   21574 five_prime_UTR
   -   19091 gene
   -   12847 three_prime_UTR
   -   5905 region
   -   2420 ncRNA_gene
   -   1056 snRNA
7) Having analyzed this GFF file, does it seem like a complete and well-annotated organism?
   - n/a
  
