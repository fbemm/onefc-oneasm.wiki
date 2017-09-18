# Assembly Command Snippets

## Minimap (Real time: 21790.387 sec; CPU: 59044.524 sec)

`minimap -Sw5 -L100 -m0 -t8 ont.fastq ont.fastq | gzip -1 > ont.paf.gz`
 
## miniasm (Real time: 63.362 sec; CPU: 62.930 sec)

`miniasm -f ont.fastq ont.paf.gz > ONTmin.gfa`
 
## GFA2Fasta

awk '/^S/{print ">"$2"\n"$3}' ONTmin.gfa | fold > ONTmin_IT0.fasta
