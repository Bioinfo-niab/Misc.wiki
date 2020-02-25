FASTQ reads are aligned to reference and stored as a BAM file. We can recreate raw FASTQ files from on the BAM file by using samtools, and  bedtools.

From each bam, we need to extract:<br>
    reads that mapped properly as pairs (-f 1) <br>
    reads that didn’t map properly as pairs (both didn’t map, or one didn’t map -F 12) <br>

samtools view -u -f 1 -F 12 lib_002.sorted.md.bam > lib_002_map_map.bam <br>

The -f (include)and -F (ignor) filter using flags in column 2 of the BAM file. -u flag creates uncompressed BAM output rather than default compressed BAM output, so the files will be larger.

```
There are three ways a read might not have mapped as a proper pair. 
A. The first read mapped but the paired read did not (R1 mapped, R2 unmapped)
samtools view -u -f 8 -F 260 lib_002.sorted.md.bam > lib_002_map_unmap.bam

B. The first read did not map but the paired read did (R1 unmapped, R2 mapped)
samtools view -u -f 4 -F 264 lib_002.sorted.md.bam > lib_002_unmap_map.bam

C. Neither paired read mapped at all. Again, flags will be used to filter the original BAM file (R1 & R2 unmapped)
samtools view -u -f 12 -F 256 lib_002.sorted.md.bam > lib_002_unmap_unmap.bam


        merge the three files that contain at least one unmapped pair.
        samtools merge -u lib_002_unmapped.bam lib_002_unmap_map.bam lib_002_map_unmap.bam lib_002_unmap_unmap.bam
        
        BAM files must be resorted so that they are ordered by read ID instead of location in the reference.
        samtools sort -n lib_002_map_map.bam lib_002_mapped.sort
        samtools sort -n lib_002_unmapped.bam lib_002_unmapped.sort

        Check correct number of reads and redundancy (no) by using flagstat

        samtools flagstat lib_002.sorted.md.bam

         ## output
         # 160673944 + 0 in total (QC-passed reads + QC-failed reads)
         # 44648692 + 0 duplicates
         # 136861465 + 0 mapped (85.18%:-nan%)
         # 160673944 + 0 paired in sequencing
         # 80336972 + 0 read1
         # 80336972 + 0 read2
         # 123173914 + 0 properly paired (76.66%:-nan%)
         # 123173914 + 0 with itself and mate mapped
         # 13687551 + 0 singletons (8.52%:-nan%)
         # 37581548 + 0 with mate mapped to a different chr
         # 28422566 + 0 with mate mapped to a different chr (mapQ>=5)

        Ensure total number of reads (unmapped + mapped reads) by samtools

         samtools view -c lib_002_mapped.sort.bam
         ## output
         # 123173914

         samtools view -c lib_002_unmapped.sort.bam
         ## output
         # 37500030

       Sum these two numbers (123173914+37500030) should equal to 160673944

       extract the FASTQ reads into two paired read files, as follows.
       bamToFastq -i lib_002_mapped.sort.bam -fq lib_002_mapped.1.fastq -fq2 lib_002_mapped.2.fastq 
       bamToFastq -i lib_002_unmapped.sort.bam -fq lib_002_unmapped.1.fastq -fq2 lib_002_unmapped.2.fastq 

      then it also makes sense to combine both the first and paired reads together from the mapped and unmapped files.

         cat lib_002_mapped.1.fastq lib_002_unmapped.1.fastq > lib_002.1.fastq
         cat lib_002_mapped.2.fastq lib_002_unmapped.2.fastq > lib_002.2.fastq
```
