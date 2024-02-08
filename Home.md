Welcome to the Grootmyers_EPP_531_Applied_Genome_Analytics wiki!

Lab 1 - Introduction to Command Line

1. Create a new screen named "LAB_1".

---
screen –S LAB_1
---

2. Create a new directory named "Commandline_Lab".

---
mkdir Commandline_Lab
---

3. Change into the directory you just created.

---
cd Commandline_Lab
---

4. Check the contents of the directory.

---
ls
---

5. Make a text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it.

---
nano Text_1.txt
---

Copy "Welcome to Applied Genome Analytics" into text file

6. Save the file.

ctrl+o --> enter --> ctrl+x

7. Rename the file to "Myfile_1.txt".

---
mv Text_1.txt Myfile_1.txt
---

8. Export the file from Sphinx to your Local computer.

Used WinSCP

9. Delete the file "Myfile_1.txt".

---
rm Myfile_1.txt
---

10. Import the file "Myfile_1.txt" from local to Sphinx.

Used WinSCP

11. Download the data onto your computer. [Data](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)

Used Google Chrome and PeaZip

12. Import the folder to the current working directory.

Used WinSCP

13. count the number of files in the folder.

---
cd Data
ls | wc -l
---

14. Peek into the file named "mgGenes.txt".

---
more mgGenes.txt
---

15. Count the number of genes in the file "mgGenes.txt".

---

---

16. List the first 10 and last 10 lines of file "mgGenes.txt".

---

---

17. Count the no. of genes on positive strand in "mgGenes.txt".

---

---

18. Count the no. of genes on negative strand in "mgGenes.txt".

---

---

19. Compare it to the number of gene.

---

---

20. Find the flaw.

---

---

21. Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.

---
#Use nano

---

22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".

---

---

23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".

---

---

24. Count the number of genes again in both the files.

---

---

25. Extract line 250 from the file "mgGenes.txt".

---

---

26. Exit the screen.

---

---