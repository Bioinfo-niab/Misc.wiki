How to build database

### download genome gtf, protein, transcript sequence in data/Genome
mkdir data/BosIndicus
cp genes.gtf  protein.fa  regulation.gbff data/BosIndicus

### download genome gtf, protein, transcript sequence in data/Genome
cp BosIndicus.fa /data/genome


### edit snpEff config file
BosIndicus : Bovine


### To run snpeff for vcf file
java -Xmx4g -jar /Bioinfo/snpEff/snpEff.jar eff BosIndicus HM_LM_filteredSNP_Annotation.recode.vcf > snpEff.milk_out_new.vcf


