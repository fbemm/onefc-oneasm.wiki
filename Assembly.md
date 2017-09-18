# Assembly Command Snippets

## Minimap

`minimap -Sw5 -L100 -m0 -t8 ont.fastq ont.fastq | gzip -1 > ont.paf.gz`

_Real time: 21790.387 sec; CPU: 59044.524 sec_
 
## miniasm

`miniasm -f ont.fastq ont.paf.gz > ONTmin.gfa`

_Real time: 63.362 sec; CPU: 62.930 sec_
 
## GFA2Fasta

`awk '/^S/{print ">""\n"}' ONTmin.gfa | fold > ONTmin_IT0.fasta`
