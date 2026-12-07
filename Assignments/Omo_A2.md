# Assignment 2 

## 1. Loaded Dice 
### A- reword 
```R
set.seed(123)

roll_dice <- function(n) {
  dice1 <- sample(1:6,n, replace = TRUE)
  dice2 <- sample(1:6,n, replace = TRUE)
  total <- dice1 + dice2
  return(total)
}
results <- roll_dice(100000)
distribution <- table(results)/length(results)
distribution
barplot(distribution,
  main = "Distribution of Two Fair Dice"
  xlab= "Sum of Dice"
  ylab = "Probability")
```

### B
```R
equal7 <- mean(rolls==7)
less7 <- mean(rolls < 7)
more7 <- mean(rolls > 7)

equal7
less7
more7
```
### C

```R
probability <- less 7^3 * equal7^2
probability * 100
Output: 0.1981633
```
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
### B
```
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

head(grades$FinalGrade) # displays the final grade for the first 6 students  
Output:[1] 79.47477 62.73705 72.38841 85.54977
[5] 76.25614 68.55705
```
### C
``` R
system.time({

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
```
### D
# Create a function to assign letter grades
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
## 3. Parallelize that!

### A

### B

### C
