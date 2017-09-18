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

## minimap (reads2genome)

`minimap ONTmin_IT0.fasta ont.fastq > ONTmin_IT0.paf`
 
_Real time: 68.842 sec; CPU: 208.186 sec_
 
## racon (IT1)
racon -t 4 ont.fastq ONTmin_IT0.paf ONTmin_IT0.fasta ONTmin_IT1.fasta

21:20:05 – 1:59:34
 
Mapping with minimap 2x
minimap KBS_X220_alb_1d_108_all.minimap.racon1.fasta KBS_X220_alb_1d_108_all.fastq  >KBS_X220_alb_1d_108_all.minimap.mapping2.paf

Real time: 68.370 sec; CPU: 206.952 sec
 
Racon 2x
racon -t 4 KBS_X220_alb_1d_108_all.fastq KBS_X220_alb_1d_108_all.minimap.mapping2.paf KBS_X220_alb_1d_108_all.minimap.racon1.fasta KBS_X220_alb_1d_108_all.minimap.racon2.fasta
 
04:19:59 - 08:50:20
 
minimap 3x
minimap KBS_X220_alb_1d_108_all.minimap.racon2.fasta KBS_X220_alb_1d_108_all.fastq  >KBS_X220_alb_1d_108_all.minimap.mapping3.paf

Real time: 65.045 sec; CPU: 198.059 sec
 
Racon 3x 
racon -t 4 KBS_X220_alb_1d_108_all.fastq KBS_X220_alb_1d_108_all.minimap.mapping3.paf KBS_X220_alb_1d_108_all.minimap.racon2.fasta KBS_X220_alb_1d_108_all.minimap.racon3.fasta

