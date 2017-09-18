# Assembly Command Snippets

## minimap

`minimap -Sw5 -L100 -m0 -t8 ont.fastq ont.fastq | gzip -1 > ont.paf.gz`

_Real time: 21790.387 sec; CPU: 59044.524 sec_
 
## miniasm

`miniasm -f ont.fastq ont.paf.gz > ONTmin.gfa`

_Real time: 63.362 sec; CPU: 62.930 sec_
 
## GFA2Fasta

`awk '/^S/{print ">""\n"}' ONTmin.gfa | fold > ONTmin_IT0.fasta`

# Polishing Command Snippets

## minimap (reads2genome IT1)

`minimap ONTmin_IT0.fasta ont.fastq > ONTmin_IT0.paf`
 
_Real time: 68.842 sec; CPU: 208.186 sec_
 
## racon (IT1)

`racon -t 4 ont.fastq ONTmin_IT0.paf ONTmin_IT0.fasta ONTmin_IT1.fasta`

_Real time: 16769 sec;_

## minimap (reads2genome IT2)

`minimap ONTmin_IT1.fasta ont.fastq > ONTmin_IT1.paf`

_Real time: 68.370 sec; CPU: 206.952 sec_
 
## racon (IT2)

`racon -t 4 ont.fastq ONTmin_IT1.paf ONTmin_IT1.fasta ONTmin_IT2.fasta`

_Real time: 16279 sec;_
 
## minimap (reads2genome IT3)

`minimap ONTmin_IT2.fasta ont.fastq > ONTmin_IT2.paf`

_Real time: 65.045 sec; CPU: 198.059 sec_
 
## racon (IT3)

`racon -t 4 ont.fastq ONTmin_IT2.paf ONTmin_IT2.fasta ONTmin_IT3.fasta`

_Real time: 15444 sec;_