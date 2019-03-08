# NOVOPlasty - The organelle assembler
NOVOPlasty is a de novo assembler and variance caller for short circular genomes.  
For the moment NOVOPlasty only supports whole genome Illumina paired-end reads as input.

**Last updates: 04/08/18 version 2.7.2**  
- A bug in the variance caller is resolved
- Added new read ids                                                                       
**07/06/18**                                                                                      
- There was a bug since version 2.2.3 that made seed files, where the bases weren't in CAPs (actg in stead of ACTG), unreadable    and outputted INVALID SEED ERROR.
- A new option was added to the config file (Use Quality Scores), Use this option for the 300 bp Illumina reads (as long as their high error rates aren't fixed) UPDATE CONFIG FILE!                                                                      
**24/05/18**                                                                                                  
- Version 2.6.8 and 2.6.9 had a bug that read the discriptions of the config file in stead of your input                  
**23/05/18**                                                                                                         
- Improved assembly in SNR regions                                                              
**19/05/18**                                                                                            
- Forgot to delete a line of code that prevented to use more than 15 GB of RAM, use version 2.6.8. or higher! 
- Problems with incorrect reading of the config file (especially with Windows) should be resolved
- UPDATED CONFIG FILE!   
**16/04/18**                                                                                            
- Read ids that end with '1:N:0:1' lead to errenous results with versions 2.6.5 and 2.6.6                                  
**11/03/18**                                                                                       
- Automatic insert size was inaccurate for version 2.6.4 (fixed)
- Resolved some bugs and small improvements.  
- Improved Heteroplamsy calling                                                          
**20/02/18**                                                                                     
- UPDATED CONFIG FILE!                                                                                  
- There are two new options, a basic variance and heteroplasmy caller
- Improved reference guidance
- Resolved some bugs and small improvements.                                                                                                                                     