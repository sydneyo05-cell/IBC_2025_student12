# Assignment 2 

## 1. Loaded Dice 
### A
```R
# Create a function to simulate rolling two dice
roll_dice <- function(n) {

  # Randomly sample numbers 1 through 6
  dice1 <- sample(1:6, size=n, replace=T)
  dice2 <- sample(1:6, size=n, replace=T)

  return(dice1 + dice2)# Return the sum of the dice
}

nExp <- 100000# Define the number of simulations

results <- roll_dice(nExp)# Simulate the dice rolls
probs <- table(results)/nExp# Calculate probabilities

probs# Display probabilities

barplot(probs, xlab="Sum of Dice", ylab="Probability")# Visualize the results
```
Explanation: The function randomly samples numbers between 1 and 6 for two fair dice and returns their sum. I simulated 100,000 rolls to estimate the probability distribution. I then divided the frequency of each sum by the total number of simulations and created a barplot to visualize the results.
### B
```R
equal7 <- sum(results == 7)/nExp # Probability of rolling exactly 7

less7 <- sum(results < 7)/nExp # Probability of rolling less than 7

more7 <- sum(results > 7)/nExp # Probability of rolling more than 7

# Display probabilities
equal7
less7
more7
Output:
> equal7
[1] 0.16629
> less7
[1] 0.4187
> more7
[1]  0.41501
```
Explanation: I calculated the probability of each outcome by dividing the number of simulations that met each condition by the total number of simulations. The probability of rolling exactly 7 was 16.629%, less than 7 was 41.87%, and more than 7 was 41.501%.
### C

```R
probability <- less7 * less7 * less7 * equal7 * equal7 # Calculate the probability of winning all five bets

probability * 100 # Display the probability as a percentage
Output: [1] 0.2029743
```
Explanation: Since each dice roll is independent, I multiplied the probability of rolling less than 7 three times by the probability of rolling exactly 7 twice. I then multiplied the result by 100 to express it as a percentage. The probability of my friend winning all five bets by chance is approximately 0.203%. Although this is unlikely, it does not necessarily prove that the dice are loaded.
## 2. Final Grade 
### A
```R
grades <- read.csv("2214_Grades_sim.csv") # import CSV 

head(grades) # view the first six rows of the dataset 

colnames(grades) # views the names of the columns for the dataset 

final_grade <- function(P, A, G, topic, presentation, report, final) { #function to calculate the students final grade

  FP <- 0.05*topic + 0.10*presentation + 0.425*report + 0.425*final #calculates the final grade using the equation for the class 

  grade <- 0.4*mean(P) + 0.15*mean(A) + 0.15*mean(G) + 0.3*FP # calculates the average grade for each category 

  return(grade) #returns the final grade for the student 
}
```
Explanation: I imported the CSV file and looked at the data using head() and colnames(). I created a function that calculates a student's final grade using the grading percentages provided in the assignment.
### B
```R
loop_time <- system.time({ # Measure the execution time of the loop

FinalGrade <- c() #creates an empty vector to store the final grades

for (student in 1:nrow(grades)) { #loops through each student 

# Calculate and save each student's final grade
FinalGrade[student] <- final_grade(
    sapply(grades[student, 2:12], mean),  # Practicals
    sapply(grades[student, 13:14], mean), # Assignments
    sapply(grades[student, 15:16], mean), # Peer grading
    grades[student, 17], # Project topic
    grades[student, 18], # Proposal presentation
    grades[student, 19], # Final report
    grades[student, 20]) # Final presentation
}

grades$FinalGrade <- FinalGrade # Add final grades to the dataset
})
head(grades$FinalGrade) # displays the final grade for the first 6 students  
Output:[1] 79.47477 62.73705 72.38841 85.54977
[5] 76.25614 68.55705
loop_time # Display execution time
 user  system elapsed 
  0.005   0.001   0.005
```
Explanation: I used a for loop to go through each student and calculate their final grade using the function from Part A. I stored the final grades in a vector and added them as a new column in the dataset. I also used system.time() to see how long the code took to run.
### C
``` R
vector_time <- system.time({

  # Calculate the average for each category
  practicals <- apply(grades[,2:12], 1, mean)
  assignments <- apply(grades[,13:14], 1, mean)
  peer <- apply(grades[,15:16], 1, mean)

  # Calculate the final project grade
  project <- 0.05*grades[,17] + 0.10*grades[,18] +
             0.425*grades[,19] + 0.425*grades[,20]

  # Calculate the final grade
  grades$VectorGrade <- 0.4*practicals + 0.15*assignments +
                        0.15*peer + 0.3*project
})

# Display the first six final grades
head(grades$VectorGrade)
Output:[1] 79.47477 62.73705 72.38841 85.54977
[5] 76.25614 68.55705

all.equal(grades$FinalGrade, grades$VectorGrade) #Check that both methods produce the same results
Output: TRUE # this is good and what we want 

vector_time
Output:
 user  system elapsed 
  0.000   0.000   0.001 
```
Explanation: I used apply() to calculate the average grades for each category. I then used these averages to calculate the final grades for all students without using a for loop. I compared the execution times and used all.equal() to make sure both methods gave the same results.

The loop took 0.005 seconds, while the vectorized method took 0.001 seconds. Vectorization was faster because it calculated the grades without going through each student individually using a for loop.
### D
```R
letter_grade <- function(grade) { # used the letter grade chart from Github to assign the letter grade with final grade value 
  if (grade >= 93) "A"
  else if (grade >= 90) "A-"
  else if (grade >= 87) "B+"
  else if (grade >= 83) "B"
  else if (grade >= 80) "B-"
  else if (grade >= 77) "C+"
  else if (grade >= 73) "C"
  else if (grade >= 70) "C-"
  else if (grade >= 67) "D+"
  else if (grade >= 63) "D"
  else if (grade >= 60) "D-"
  else "F"
}

# Apply the function to all students
grades$LetterGrade <- sapply(grades$FinalGrade, letter_grade)

# Display the first six letter grades
head(grades$LetterGrade)
Output:[1] "C+" "D-" "C-" "B"  "C"  "D+"
```
Explanation: I created a function that converts numerical grades into letter grades using the grading scale provided in the assignment. I used sapply() to assign a letter grade to each student and added the results as a new column in the dataset.

Results: The first six students received a C+, D-, C-, B, C, and D+. These letter grades match their numerical grades calculated in Part B.
## 3. Parallelize that!
### A. Connecting to TinkerCliffs

I logged into the TinkerCliffs HPC cluster using
Virginia Tech's Open OnDemand portal and a VPN since i was off campus. 

```bash

cd /scratch/marquezlab/BIOL2214/ # Navigate to the assignment directory

ls # View the files in the directory

cat SampleList.txt # View the list of accession numbers

cat download_clean_qc.sh # View the script that was given with our A2
```

**Explanation:**

I connected to TinkerCliffs and navigated to the BIOL2214
directory. I used cat to view the NCBI accession numbers
in SampleList.txt. The download_clean_qc.sh script is used
to download, filter, and calculate quality control metrics
for the genetic sequence data.
### B
```bash
mkdir Sydney_Omo # Create a folder with my name

cd Sydney_Omo # Navigate into my folder

pwd # check my location 
Output: /scratch/marquezlab/BIOL2214/Sydney_Omo
```
Explanation: I used mkdir to create a folder with my name, cd to
navigate into the folder, and pwd to confirm my location.

### C
```bash
for sample in `cat ../SampleList.txt`; do
  sbatch --account=biol2214 --cpus-per-task=2 --mem=8G --export=ALL,sample=$sample --output=$sample.log ../download_clean_qc.sh || break
done

squeue -u $USER # Check job status

Explanation: I used a for loop to submit one job for each of the 58 accession numbers. Each job requested two CPUs and 8 GB of memory. I used squeue to check the status of the jobs and it said it was done. 

Results: All 58 jobs were submitted successfully. When I checked the job status, five jobs were running and 53 jobs were pending.

sacct -X -u $USER --format=JobID,State,ExitCode # Check if the jobs completed
Output:
JobID             State ExitCode 
------------ ---------- -------- 
9361931       COMPLETED      0:0 
9361932       COMPLETED      0:0 
9361933       COMPLETED      0:0 
9361934       COMPLETED      0:0 
9361935       COMPLETED      0:0 
9361936       COMPLETED      0:0 
9361937       COMPLETED      0:0 
9361938       COMPLETED      0:0 
9361939       COMPLETED      0:0 
9361940       COMPLETED      0:0 
9361941       COMPLETED      0:0 
9361942       COMPLETED      0:0 
9361943       COMPLETED      0:0 
9361944       COMPLETED      0:0 
9361945       COMPLETED      0:0 
9361946       COMPLETED      0:0 
9361947       COMPLETED      0:0 
9361948       COMPLETED      0:0 
9361949       COMPLETED      0:0 
9361950       COMPLETED      0:0 
9361951       COMPLETED      0:0 
9361952       COMPLETED      0:0 
9361953       COMPLETED      0:0 
9361954       COMPLETED      0:0 
9361955       COMPLETED      0:0 
9361956       COMPLETED      0:0 
9361957       COMPLETED      0:0 
9361958       COMPLETED      0:0 
9361959       COMPLETED      0:0 
9361960       COMPLETED      0:0 
9361961       COMPLETED      0:0 
9361962       COMPLETED      0:0 
9361963       COMPLETED      0:0 
9361964       COMPLETED      0:0 
9361965       COMPLETED      0:0 
9361966       COMPLETED      0:0 
9361967       COMPLETED      0:0 
9361968       COMPLETED      0:0 
9361969       COMPLETED      0:0 
9361970       COMPLETED      0:0 
9361971       COMPLETED      0:0 
9361972       COMPLETED      0:0 
9361973       COMPLETED      0:0 
9361974       COMPLETED      0:0 
9361975       COMPLETED      0:0 
9361976       COMPLETED      0:0 
9361977       COMPLETED      0:0 
9361978       COMPLETED      0:0 
9361979       COMPLETED      0:0 
9361980       COMPLETED      0:0 
9361981       COMPLETED      0:0 
9361982       COMPLETED      0:0 
9361983       COMPLETED      0:0 
9361984       COMPLETED      0:0 
9361985       COMPLETED      0:0 
9361986       COMPLETED      0:0 
9361987       COMPLETED      0:0 
9361988       COMPLETED      0:0

# this output verifies that the code is complete

ls # lists the files 

# Count the generated files and folders
find . -maxdepth 1 -name "*.html" | wc -l 
Output: 116

find . -maxdepth 1 -name "*.fastq.gz" | wc -l
Output: 116

find . -maxdepth 1 -name "*.zip" | wc -l
Output: 116

find . -mindepth 1 -maxdepth 1 -type d | wc -l
Output: 58
```
Explanation: I used the sacct command to check the status of my submitted jobs and make sure they finished without errors. All 58 jobs completed successfully. I then counted the files and confirmed that I had 116 HTML files, 116 FASTQ files, and 116 ZIP files (two of each per sample), along with 58 folders.
