# Dept of Medical Genetic's Bioinformatics Workshop: An Introduction

In this workshop, we will introduce you to the typical workflow for preparing a whole genome sequencing (WGS) dataset from a `.fastq` file to a `.vcf` file for SNPs and INDELs. For the purpose of this workshop, the dataset have been pre-prepared and edited to serve the workshop's purpose. All tools and files required have been installed and uploaded to this computer prior to this workshop.

Original data can be obtained at NCBI SRA with accension number `SRR062634`. This data was a part of the 1000 Genomes Full Production low coverage WGS population sequencing. This workshop's module is adapated from the Genome Sequence Analysis Course by Wellcome Connecting Science and modified to be used with the GATK Best Practices. You can try accessing their modules [here](https://wcscourses.github.io/Genome-Sequence-Analysis-Standardised-Resources/welcome.html).

>[!info] # Aim of this short workshop
>1. The hardest part of learning something new is knowing where to start. 
>2. Understanding concepts first. You don't have to know or memorise everything.
>3. Efficient googling. You know what you don't know.
>4. Don't be afraid of the terminal.
>5. Learn something by the end of the worksop.

Computer programmes that will make your learning easier:
1. Text editor (VScode, notepad++, etc.)
2. Obsidian (as the files prepared here is in `.md` format)
3. Any chatbot of your preference (Gemini, ChatGPT, etc.) as we are not software engineers or anything. These tools help you learn and troubleshooting. But dont rely blindly.

# Section 1️⃣: Introduction to LINUX
## 1.1 Navigating Windows Subsystem for Linux (WSL)

Before starting, let's try answering the questions below.

>[!faq] Question 1.1
>(a) What is an operating system? Is Linux an operating system, and why? What about Ubuntu?
>(b) What is a graphical user interphase (GUI), and what is a terminal?
>(c) Why is bioinformatics so reliant on Linux?

When to use WSL2, a VM, or installing a whole distro?

| **Feature**               | **WSL2 (Windows Subsystem for Linux)**                                                  | **Virtual Machine (VirtualBox / VMware)**                                               | **Full Distro (Native / Dual-Boot)**                                                        |
| ------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Setup Complexity**      | **Low:** One command in PowerShell (`wsl --install`).                                   | **Moderate:** Download software, install an ISO, configure RAM/disk limits.             | **High:** Requires disk partitioning, USB installer, and UEFI/bootloader setup.             |
| **Performance**           | **High:** Near-native CPU/RAM; fast command-line execution.                             | **Low to Moderate:** High overhead from running two full operating systems.             | **Maximum:** 100% native CPU, full RAM access, and direct disk speed.                       |
| **Host Integration**      | **Seamless:** Open files directly from Windows; easy integration with VS Code.          | **Isolated:** Requires setting up shared folders or network sharing manually.           | **None:** Must shut down and reboot to switch between operating systems.                    |
| **Storage & I/O Speed**   | Fast inside the Linux virtual disk, but slow when accessing `/mnt/c/` directly.         | Moderate to slow; fixed virtual disk files can fragment or run out of space.            | Fastest possible; essential for reading/writing huge NGS data files (FASTQ/BAM).            |
| **Safety / Risk to Host** | **Safe:** Linux is contained; won't corrupt Windows system files.                       | **Safest:** Fully isolated sandbox; can be deleted or snapshotted anytime.              | **Moderate Risk:** Accidental formatting during setup can delete personal data.             |
| **Best Used For**         | Everyday bioinformatics pipelines, Conda environments, and Windows users in a workshop. | Beginners needing a pre-configured image (`.ova`) with everything installed beforehand. | Production pipelines, large-scale alignment/assembly, and long-term computational research. |

Now, follow along the instructions of the facilitator on how to launch `Ubuntu-26.04` on WSL. 

>[!faq] Question 1.1
>(d) What do you see on the terminal? Try explaining what do you think the interface means.

## 1.2 Let's build some confidence

The aim of this section is to introduce several key concepts and commands in Linux; and making sure you are not affraid with the terminal. We have prepared some files for you to play around. Now, let's try navigating to those files.

>[!tip] # All linux command follows the same structure:
>
>```
>command [options] [arguments]
>```
>
>- `command`: The executable program or built-in utility you want the system to run.
>- `options`: Also known as `flags`, these are modifiers that change how the command executes. They alter default behavior or turn specific features on and off.
>- `arguments`: The data, files, paths, or values the command operates upon.

Directories are the Unix equivalent of folders on a PC or Mac. They are organised in a hierarchy, so directories can have sub-directories and so on. Directories are very useful for organising your work and keeping your account tidy - for example, if you have more than one project, you can organise the files for each project into different directories to keep them separate. 

You can think of directories as rooms in a house. You can only be in one room (directory) at a time. When you are in a room you can see everything in that room easily. To see things in other rooms, you have to go to the appropriate door and crane your head around. Unix works similarly, moving from directory to directory to access files. The location or directory that you are in is referred to as the current working directory.

Let's update Ubuntu first before we proceed.

```sh
sudo apt update -y
```

### 1.2.1 Navigating using `pwd` and `cd`

Let’s check that you’re in the right place. Type the command below in the terminal window followed by the `Enter` key.

```sh
pwd
```

The command pwd stands for print working directory. To determine where you are in the hierarchy you can use the pwd command to display the name of the current working directory. The current working directory may be thought of as the directory you are in, i.e. your current position in the file-system tree.

Then continue through the course, entering any commands that you encounter (highlighted in a grey box with a keyboard symbol) into your terminal window. Let’s start by moving into the directory called `basic`.

```sh
cd ./bengkel/section_1/basic/
```

Before getting started there are some general points to remember that will make your life easier:
- Unix is case sensitive - typing `pwd` is not the same as typing `PWD`.
- Often when you have problems with Unix, it is due to a spelling mistake. Check that you have not missed or added a space. Pay careful attention when typing commands across a couple of lines.
- Typing out directory or file names is really boring and you’re likely to make typos which will at best make your command fail with a strange error and at worst overwrite some of your carefully crafted analysis. Tab completion is a trick which normally reduces this risk significantly.

>[!tip] There are some shortcuts for referring to directories:
>
`.` Current directory (one full stop)
>
>`..` Directory above in the hierarchy (two full stops)
>
>`~` Home directory (tilde)
>
>`/` Root of the file system (like C: in Windows)

### 1.2.2 Listing contents with `ls`

The command `ls` stands for list and can be used to list the contents of a directory. To list the contents of your current working directory type:

```sh
ls
```

You should see that there are 3 items in this directory.

To list the contents of a directory with extra information about the items type:

```sh
ls -l
```

Instead of printing out a simple list, this should have printed out additional information about each file. Note that there is a space between the command `ls` and the `-l`. There is no space between the dash and the letter `l`.

The `-l` is our first example of an `option`. Many commands have options which change their behaviour but are not always required.

>[!faq] Question 1.2.2
>(a) What do each of the columns represent? (file permissions, file owner, group owner, size, date)

To list all contents of a directory including hidden files and directories (hidden files and directories are not shown by default and are used to help important data from being deleted) type:

```sh
ls -a -l
```

This is an example of a command which can take multiple options at the same time.

>[!faq] Question 1.2.2
>(b) How many hidden files and directories are there?

Try the same command but with the `-h` option:

```sh
ls -lah
```

You’ll also notice that we’ve combined `-l -a -h` into what appears to be a single `-lah` option. It’s almost always ok to do this for options which are made up of a single dash followed by a single letter.

>[!faq] Question 1.2.2
>(c) What does the `-h` option do?

To list the contents of the directory called `Pfalciparum` with extra information type:

```sh
ls -l Pfalciparum/
```

In this case we gave `ls` an argument describing the relative path to the directory Pfalciparum from our current working directory. Arguments are very similar to options but they often refer to things which are not prefixed with dashes.

>[!faq] Question 1.2.2
>(d) How many files are there in this directory?

### 1.2.3 Finding with `find`

The `find` command can be used to find files matching a given pattern. It can be used to recursively search the directory tree for a specified name, seeking files and directories that match the given name.

To find all files in the current directory and all its subdirectories that end with the suffix gff:

```sh
find . -name "*.gff"
```

>[!faq] Question 1.2.3
>(a) How many `gff` files did you find?

To find all the subdirectories contained in the current directory type:

```sh
find . -type d
```

>[!faq] Question 1.2.3
>(b) How many subdirectories did you find?

### 1.2.4 Copy, paste, delete

The command `cp` stands for copy. The `cp` command will copy a file from one location to another and you will end up with two copies of the file.

To copy the file `Styphi.gff` to a new file called `StyphiCT18.gff` type:

```sh
cp Styphi.gff StyphiCT18.gff
```

Use `ls` to check the contents of the current directory for the copied file:

```sh
ls
```

The `mv` command stand for move. The `mv` command will move a file from one location to another. This moves the file rather than copies it, therefore you end up with only one file rather than two. 

When using the command, the path or pathname is used to tell Unix where to find the file. You refer to files in other directories by using the list of hierarchical names separated by slashes. For example, the file called `StyphiCT18.gff` in the directory `Styphi` has the path `Styphi/StyphiCT18`. If no path is specified, Unix assumes that the file is in the current working directory.

To move the file `StyphiCT18.gff` from the `Styphi` directory to the current directory type:

```sh
cd ..
```

```sh
mv Styphi/StyphiCT18.gff .
```

Use the `ls` command to check the contents of the `Styphi` directory and the current directory to see that `StyphiCT18.gff` has been moved.

```sh
ls Styphi
```

```sh
ls
```

The command `rm` stands for remove. The `rm` command will delete a file permanently from your computer so take care! 

To remove the copy of the S. typhi file, called `StyphiCT18.gff` type:

```sh
rm StyphiCT18.gff
```

Use the `ls` command to check the contents of the current directory to see that the file `StyphiCT18.gff` has been removed.

```sh
ls
```

Unfortunately there is no “recycle bin” on the command line to recover the file from, so you have to be careful!

>[!faq] Question 1.2.4
>To begin, open a terminal window, navigate to the basic directory under the the unix directory and then complete the exercise below.
>
>(a) Use the `ls` command to show the contents of the basic directory.
>(b) How many files are there in the `Pfalciparum` directory?
>(c) What is the largest file in the `Pfalciparum` directory?
>(d) Move into the `Pfalciparum` directory.
>(e) How many files are there in the `fasta` directory?
>(f) Copy the file `Pfalciparum.bed` in the `Pfalciparum` directory into the annotation directory.
>(g) Move all the `fasta` files in the directory `Pfalciparum` to the `fasta` directory.
>(h) How many files are there in the `fasta` directory?
>(i) Use the `find` command to find all `.gff` files in the Unix directory, how many files did you find?
>(j) Use the `find` command to find all the `fasta` files in the Unix directory, how many files did you find?

## 1.3 Conda environments

As you work with more bioinformatics tools, you may run into problems such as missing packages, conflicting versions, etc. Some tools are extremely hard to build and install yourself. Nowadays, for general sequencing processing and analysis, you can avoid most of these issues by using an environment and package manager. 

A `conda` environment is an isolated, self-contained virtual workbench on your computer that bundles specific bioinformatics software together with its exact required background files and programming languages, ensuring that tools with conflicting requirements never clash or break each other. 

For bioinformatics research, this separation is essential because it allows users to install complex tools without administrative privileges on shared computing clusters, prevents software updates from disrupting other pipelines, and enables true scientific reproducibility by letting anyone rebuild the exact same computational setup anywhere using a single recipe file.

Think of it like an assortment of pre-assembled, modular molecular biology assay kits kept in separate boxes on your lab shelf. Instead of tossing every primer, enzyme, buffer, and master mix from five different protocols into one communal drawer—where reagents inevitably cross-contaminate or spoil each other's reactions—each kit stays closed with its own specific components inside. 

When you need to run a PCR, you take down only that box, work exclusively with the exact reagents calibrated for that reaction, and close the lid when you finish, confident that your next sequencing or extraction kit remains completely undisturbed.

Let's start by activating a conda environment previously created for this workshop named `ngs`.

```sh
conda activate ngs
```

Now, let's check if we have all the needed packages to proceed further in this module.

```sh
conda list | grep -E "gatk|bwa|samtools|fastqc"
```

Seems like we don't have `fastqc` installed yet. Try installing your first package using conda.

```sh
conda install fastqc
```

When doing your bioinformatics work, avoid installing packages using commands such as `sudo apt install` or `sudo apt-get` or any other form of installation from various package managers, if possible. Unless you are definitely sure what you are doing. Even within `conda` itself, set the package sources to strictly prioritise `conda-forge` > `bioconda` > `nodefaults`. 

(But don't worry about this now.)

Common issues, as explained before, often happens due to multiple packages from different sources, different versions, different dependencies often corrupt each other. 

And, trust me. It is a headache troubleshooting these problems 😵‍💫
## 1.4 Summary

You have now been introduced to the basics of the Linux system and now not affraid to venture into using the terminal. You have now learned several commands to navigate directories, moving files and activating environments.

Give yourself a round of applause 👏🎉

We have only touched the surface and Linux is much more than this. And you will surely learn more in the future by yourself. 

# Section 2️⃣: Running the WGS pipeline

## 2.1 Indexing the reference genome for downstream processing

In computing and bioinformatics, indexing is like creating the index or table of contents at the back of a thick book: instead of reading through millions of lines of text from start to finish to find a specific piece of information, an index pre-records the exact locations (or file offsets) of key data points. By checking this lightweight lookup table first, software can instantly jump straight to the precise genomic region or data block it needs, saving massive amounts of memory and dramatically reducing search times from minutes to milliseconds.

We will start by navigating into the `section_2` folder. Try doing it yourself.

Now, we need to index our reference file `chr20.fa`. 

```sh
samtools faidx ./ref/chr20.fa
```

>[!question] Question 2.1
>(a) How many folders do you see in `section_2/`?
>(b) What files are being produced from the `samtools faidx` command? What are those for?

Next, run the following.

```sh
gatk CreateSequenceDictionary R=/home/genom/bengkel/section_2/ref/chr20.fa O=/home/genom/bengkel/section_2/ref/chr20.dict
```

The `CreateSequenceDictionary` command prepares our reference genome file `chr20.fa` for downstream analysis by creating a sequence dictionary `chr20.dict`, which acts as an index of chromosome metadata. 

GATK requires this companion file because it records the exact names, lengths, and unique checksums of all reference sequences, allowing tools like variant callers to quickly verify that our alignment (`BAM`) and variant (`VCF`) files perfectly match the reference build without loading gigabytes of raw sequence data into memory each time.

## 2.2 Preparing the directories

Let's find and prepare the files and directories needed to run the pipeline by assigning them to variables. Variables are one of the most basic and essential concepts in programming, used to store values. It is like a labeled storage box where you keep a piece of information—such as a file path or a sample name—so you can easily reuse it later without typing it out every single time.

Now, we will assign the variables `ref` and `known_sites` for the files `chr20.fa` and `dbsnp138_chr20.vcf.gz`, respectively. Using the `find` and `pwd` commands, complete the variable assignment using the format below.

```sh
ref="/path/to/file/chr20.fa"
known_sites="/path/to/file/dbsnp138_chr20.vcf.gz"
```

Next, let's assign the directories for the following files. Find the paths for named after the following variables.

```sh
aligned_reads="/path/to/file/aligned_reads"
reads="/path/to/file/reads"
results="/path/to/file/results"
data="/path/to/file/data"
```

It should look something like this:

```sh
ref="/home/genom/workshop/ref/chr20.fa"
known_sites="/home/genom/workshop/supporting_files/dbsnp138_chr20.vcf.gz"
aligned_reads="/home/genom/workshop/aligned_reads"
reads="/home/genom/workshop/reads"
results="/home/genom/workshop/results"
data="/home/genom/workshop/data"
```

>[!faq] Question 2.2
>Look at the commands in the following sections. Why do you think we are assigning the directories and files here to variables and not inside the commands directly?

## 2.3 Running `fastqc`

We run `fastqc` as a first-line quality control checkpoint to diagnose technical biases and library preparation artefacts in raw sequencing reads (`fastq`) before investing time and compute in downstream analysis. This helps us decide whether the raw data is clean enough to proceed or requires corrective trimming and filtering to prevent erroneous alignments and false-positive variant calls.

```sh
fastqc ${reads}/workshop_chr20_R1.fastq.gz --outdir ${reads}/
fastqc ${reads}/workshop_chr20_R2.fastq.gz --outdir ${reads}/
```

You can learn more about the `fastqc` tool [here](https://www.youtube.com/watch?v=0mjA1myU-O8).

>[!faq] Question 2.3
>(a) What is the difference between `.fastq` and `.fasta` files?
>(b) What does the `.gz` extension mean?
>(c) What do you think about the `fastqc` report?

If you ever need to trim your files in the future, some tools you can use include `fastp`, `trimmomatic`, etc.

## 2.4 Read mapping

When scientists sequence DNA from a person or organism using modern next-generation sequencing (NGS) technology, the result is a set of many shorter DNA sequences from that sample, called reads. These reads can number in the thousands or millions, and each one represents a small piece of the original genetic material. 

Reads can be produced from just one end of a DNA fragment, or from both ends; these are called single-end and paired-end reads respectively. Because raw sequencing reads are typically short, numerous, and unordered, it is initially impossible to infer any meaning out of them. They must first be compared to an appropriate reference, in a process called read alignment or read mapping.

A reference genome is a digital version of a species’ DNA used as a standard for comparison. When scientists perform NGS, they compare the resulting reads to the appropriate reference to figure out where they come from and what information they contain. The reference is stored as a big file (like `GRCh38.fa` for humans) that contains the full DNA sequence, or genome, of that species. 

For DNA, aligning short reads to a reference allows researchers to identify variations, such as single nucleotide polymorphisms (SNPs), by comparing the sequence of an individual’s DNA to the standard genome. This helps detect mutations or inherited traits

First, let's index the reference file. This only needs to be run once and can be reused for subsequent samples.

```sh
bwa-mem3 index ${ref}
```

Now, we align our `fastq` reads file to the reference.

```sh
bwa-mem3 mem -t $(nproc) -R "@RG\tID:SRR062634\tPL:ILLUMINA\tSM:SRR062634" ${ref} ${reads}/workshop_chr20_R1.fastq.gz ${reads}/workshop_chr20_R2.fastq.gz > ${aligned_reads}/workshop_chr20_paired.sam
```

>[!faq] Question 2.4
>(a) What does the `.sam` extension stands for?
>(b) The `mem` command is quite long. Can you determine which is the `command`, `options` and `arguments`? What do they stand for?
>(c) What does the `>` mean?

## 2.5 Removing duplicates

Duplicates mostly happen during the PCR amplification step in library preparation (where one original DNA molecule is copied multiple times) or as **optical duplicates** when a sequencer misidentifies a single bright cluster as two separate reads. We mark or remove them because these identical copies do not represent independent biological events; leaving them in creates an artificial bias that inflates sequencing depth, misleads variant callers into reporting false-positive mutations with artificially high confidence, or skews allele frequencies.

```sh
gatk MarkDuplicatesSpark -I ${aligned_reads}/workshop_chr20_paired.sam -O ${aligned_reads}/workshop_chr20_paired_sorted_dedup.bam
```

>[!faq] Question 2.5
>How does a `.sam` and `.bam` file differ?

## 2.6 Base quality recalibration

Base Quality Score Recalibration (BQSR) is essentially a truth check on the confidence scores given by a DNA sequencing machine. When a sequencer reads DNA, it assigns each genetic letter a score indicating how confident it is that it got that letter right, but these machines have built-in physical quirks—like becoming sloppy toward the end of a read or misreading specific letter combinations—that make them systematically overconfident or underconfident. 

BQSR fixes this by comparing the data against a known reference genome to spot the machine's actual patterns of error, and then recalibrates those raw scores so the final data reflects true, trustworthy accuracy, preventing scientists from mistaking a simple machine glitch for a real genetic mutation.

```sh
gatk BaseRecalibrator -I ${aligned_reads}/workshop_chr20_paired_sorted_dedup.bam -R ${ref} --known-sites ${known_sites} -O ${data}/recal_data.table
```

Think of `BaseRecalibrator` command as an audit that detects systematic biases in the sequencer’s self-reported quality scores. It works by comparing your sequenced reads against a reference genome, masking out known natural human variation using databases like dbSNP or gnomAD, and treating any remaining mismatches as true sequencing errors. 

By analyzing how these errors correlate with specific features—such as the reported quality score, the machine cycle, and the neighboring DNA sequence—it calculates the true, empirical error rate and summarizes these corrective rules into a recalibration table.

```sh
gatk ApplyBQSR -I ${aligned_reads}/workshop_chr20_paired_sorted_dedup.bam -R ${ref} --bqsr-recal-file ${data}/recal_data.table -O ${aligned_reads}/workshop_chr20_paired_sorted_dedup_bqsr.bam 
```

The `ApplyBQSR` command takes the correction sheet generated by `BaseRecalibrator` and physically updates the quality scores across your original dataset. It reads through your original BAM or CRAM file and adjusts every single base quality score up or down to reflect its actual, empirical probability of error rather than the sequencer's biased estimate. 

The resulting output is a newly calibrated BAM or CRAM file containing accurate, dependable quality scores, which prevents downstream variant callers from mistaking machine noise for real biological mutations.

## 2.7 Collect Alignment & Insert Size Metrics

```sh
gatk CollectAlignmentSummaryMetrics R=${ref} I=${aligned_reads}/workshop_chr20_paired_sorted_dedup_bqsr.bam O=${aligned_reads}/alignment_metrics.txt
```

```sh
gatk CollectInsertSizeMetrics INPUT=${aligned_reads}/workshop_chr20_paired_sorted_dedup_bqsr.bam OUTPUT=${aligned_reads}/insert_size_metrics.txt HISTOGRAM_FILE=${aligned_reads}/insert_size_histogram.pdf
```

## 2.8 Variant calling using `HaplotypeCaller`

`HaplotypeCaller` is GATK's germline variant caller: it takes aligned reads and reports where a sample differs from the reference as SNPs and small indels. The payoff is accurate indels, clean flanking regions, and free local phasing; the costs are speed and the diploid germline assumption (use `Mutect2` for somatic).

```sh
gatk HaplotypeCaller -R ${ref} -I ${aligned_reads}/workshop_chr20_paired_sorted_dedup_bqsr.bam -O ${results}/raw_variants.vcf
```

## 2.9 Extracting SNPs and INDELs

```sh
gatk SelectVariants -R ${ref} -V ${results}/raw_variants.vcf --select-type SNP -O ${results}/raw_snps.vcf
gatk SelectVariants -R ${ref} -V ${results}/raw_variants.vcf --select-type INDEL -O ${results}/raw_indels.vcf
```

For further filtering prior to variant annotation.

```sh
gatk VariantFiltration \
    -R "${ref}" \
    -V "${results}/raw_snps.vcf" \
    -O "${results}/filtered_snps.vcf" \
    --filter-name "SNP_FILTER" \
    --filter-expression "QD < 2.0 || FS > 60.0 || MQ < 40.0 || SOR > 3.0 || MQRankSum < -12.5 || ReadPosRankSum < -8.0"
```

```sh
gatk VariantFiltration \
  -R ${ref} \
  -V ${results}/raw_indels.vcf \
  -O ${results}/filtered_indels.vcf \
  --filter-name "INDEL_FILTER" \
  --filter-expression "QD < 2.0 || FS > 200.0 || SOR > 10.0 || ReadPosRankSum < -20.0"
```

```sh
gatk MergeVcfs \
  -I ${results}/filtered_snps.vcf \
  -I ${results}/filtered_indels.vcf \
  -O ${results}/filtered_variants.vcf.gz
```

Next, we will use wANNOVAR for variant annotation. Open the link [here](<https://wannovar.wglab.org/>).

