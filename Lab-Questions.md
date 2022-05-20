
![image](https://user-images.githubusercontent.com/98015303/169506247-3d09f660-e201-42ae-8614-a763aa2131b0.png)


There are 4 lines. Line 1 begins with '@' followed by a sequence identifier and optional descriptions. Line 2 is the raw sequence letters. Line 3 begins with '+', can be empty or followed by the same sequence identifier and description again. Line 4 shows the quality, each symbol represents the quality of corresponding base, in my case the data is in medium quality.

The data before trimming is from NCBI SRA, after trimming it’s still in the same format. But it lost information about paired-end due to fastq-dump. In other cases, /1 (paired) or /2 (not paired), or just 1:Y, 2:N, 2:Y.. in line 1 shows the information.

According to the FastQC report, there could be some issues. My data is trimmed, so Per base sequence quality, Per Sequence Quality Scores and Per base N content are nice. But content distribution (Per Base Sequence Content, Per Base GC Content) turns ‘Red’, which could be caused by overrepresented sequence, indicates the possible bias in PCR replicate. If so, this could influence the following differential analyses. But it could also due to the real differential expression.