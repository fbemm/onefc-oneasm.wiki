# Validation Command Snippets

`bwa mem -t $CPU $SEQ $PE1 $PE2 | samtools view -bS | samtools sort -T "tmp_"$SEQ -@ $CPU > $SEQ".bam"`

`samtools index $SEQ".bam"` 

`freebayes -C 1 -0 -O -q 20 -z 0.10 -E 0 -X -u -p 2 -b $SEQ".bam" -v $SEQ".vcf" -f $SEQ`