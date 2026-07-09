# Pipeline de análisis de variantes del gen PKD1

**INFO 241 — Introducción a la Bioinformática · Universidad Austral de Chile**
Trabajo Práctico Unidad 3 — Autor: Ángel Leal Carrillo

Análisis de variantes (variant calling) a partir de secuenciación masiva paired-end
(Illumina MiSeq) del exoma del gen **PKD1** humano (cromosoma 16p13.3), a partir de
dos librerías. El flujo abarca control de calidad, poda, alineamiento contra GRCh38
y llamado de variantes.

## Estructura del repositorio

| Directorio | Contenido |
|------------|-----------|
| `DNAref/` | Genoma de referencia GRCh38 y sus índices *(no versionados por tamaño)* |
| `RawReads/` | FASTQ crudos como enlaces simbólicos *(no versionados)* |
| `FastQC_rawReads/` | Reportes FastQC de los datos crudos |
| `Trimmed_reads/` | FASTQ podados con Trimmomatic |
| `FastQC_trimmedReads/` | Reportes FastQC de los datos podados |
| `Aligned_reads/` | Alineamientos y lista de BAM *(BAM/SAM no versionados)* |
| `Variant_calling/` | Variantes identificadas (`variants.vcf`) |
| `Informe/` | Informe final en PDF |

> Los archivos pesados (genoma de referencia, índices de BWA y alineamientos BAM)
> están excluidos mediante `.gitignore` porque superan el límite de GitHub. El
> pipeline es reproducible siguiendo los comandos documentados en el informe.

## Requisitos

Entorno Conda (canal bioconda), Python 3.9:

| Herramienta | Versión |
|-------------|---------|
| FastQC | 0.11.8 |
| Trimmomatic | 0.40 |
| BWA | 0.7.19-r1273 |
| Samtools | 1.23.1 |
| Bcftools | 1.23.1 |
| IGV | GRCh38/hg38 |

```bash
conda create -n bio python=3.9 -y
conda activate bio
conda install -c bioconda fastqc bwa samtools bcftools trimmomatic htslib igv -y
```

## Reproducción (resumen)

```bash
# 1. Control de calidad de datos crudos
fastqc RawReads/*.fq.gz -o FastQC_rawReads/

# 2. Poda
trimmomatic PE -phred33 RawReads/L1R1.fq.gz RawReads/L1R2.fq.gz \
  Trimmed_reads/p_L1R1.fq.gz Trimmed_reads/u_L1R1.fq.gz \
  Trimmed_reads/p_L1R2.fq.gz Trimmed_reads/u_L1R2.fq.gz \
  ILLUMINACLIP:NexteraPE-PE.fa:2:30:10:8 \
  LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:20
fastqc Trimmed_reads/p_*.fq.gz -o FastQC_trimmedReads/

# 3. Alineamiento
bwa index DNAref/GCF_000001405.40_GRCh38.p14_genomic.fna.gz
bwa mem DNAref/GCF_000001405.40_GRCh38.p14_genomic.fna.gz \
  Trimmed_reads/p_L1R1.fq.gz Trimmed_reads/p_L1R2.fq.gz > Aligned_reads/L1.sam
samtools view -b Aligned_reads/L1.sam | samtools sort -o Aligned_reads/L1.sorted.bam
samtools index Aligned_reads/L1.sorted.bam

# 4. Llamado de variantes (dos librerías en conjunto)
bcftools mpileup -f DNAref/GCF_000001405.40_GRCh38.p14_genomic.fna.gz \
  -b Aligned_reads/bam_list.txt -Ob -o Variant_calling/pileup.bcf
bcftools call -mv -Ob -o Variant_calling/variants.bcf Variant_calling/pileup.bcf
bcftools view Variant_calling/variants.bcf > Variant_calling/variants.vcf
```

## Resultados principales

- **Lecturas retenidas tras la poda:** Librería 1 = 92,0 % · Librería 2 = 78,4 %.
- **Alineamiento:** > 99 % de lecturas mapeadas en ambas librerías sobre los exones de PKD1.
- **Variantes identificadas:** 78 en total, de las cuales **13 son comunes a ambas librerías**.

Ver el detalle completo, los comandos y las figuras en el informe (`Informe/`).
