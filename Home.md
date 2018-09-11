## USN :- 2GI17CS001

## Command Name: bunzip2
## Description: 
### bunzip2 (or bzip2 -d) decompresses all specified files. Files which were not created by bzip2 will be detected and ignored, and a warning issued. bzip2 attempts to guess the filename for the decompressed file from that of the compressed file as follows:
       filename.bz2    becomes   filename 
       filename.bz     becomes   filename 
       filename.tbz2   becomes   filename.tar 
       filename.tbz    becomes   filename.tar 
       anyothername    becomes   anyothername.out

## Output Explanation: 
### Here assign.txt is compressed using bzip2 and we are using bunzip2 for decompressing.
## Output:
![](https://github.com/Aashay256/Unix-and-Shell-Programming-16CS33/blob/master/Assignment1.PNG)

## Command Attribute: -c
## Description:
### Compress or decompress to standard output.
## Output Explanation:
### Here content of assign.txt.bz2 is seen even after it being compressed. It does not get decompressed.
## Output: 
![](https://github.com/Aashay256/Unix-and-Shell-Programming-16CS33/blob/master/Assignment2.PNG)

## Command Attribute: -d
## Description:
### Force decompression. bzip2, bunzip2 and bzcat are really the same program, and the decision about what actions to take is done on the basis of which name is used. This flag overrides that mechanism, and forces bzip2 to decompress.
## Output Explanation: 
### Here assign.txt is decompressed forcefully.
## Output:
![](https://github.com/Aashay256/Unix-and-Shell-Programming-16CS33/blob/master/Assignment3.PNG)




