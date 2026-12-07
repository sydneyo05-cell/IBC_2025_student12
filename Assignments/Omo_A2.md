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
grades$FinalGrade <- NA # creates an empty column to store final grades 

for (i in 1:nrow(grades)) { # loops through each students in the dataset 
  grades$FinalGrade[i] <- final_grade( # uses the function from part A to calculate the grade
    unlist(grades[i, 2:12]), # grades for practicals
    unlist(grades[i, 13:14]), # grades for assignments
    unlist(grades[i, 15:16]), # grades for peer grades assignments
    grades[i, 17], # grades for project topic
    grades[i, 18], # grades for project proposal 
    grades[i, 19],  # final report grade
    grades[i, 20]) # final project grade
}

head(grades$FinalGrade) # displays the final grade for the first 6 students  
Output:[1] 79.47477 62.73705 72.38841 85.54977
[5] 76.25614 68.55705
```
### C
``` R
system.time({
  P <- apply(grades[,2:12], 1, mean)
  A <- apply(grades[,13:14], 1, mean)
  G <- apply(grades[,15:16], 1, mean)

  FP <- 0.05*grades[,17] + 0.10*grades[,18] +
        0.425*grades[,19] + 0.425*grades[,20]

  grades$VectorGrade <- 0.4*P + 0.15*A + 0.15*G + 0.3*FP
})
Output:[1] 79.47477 62.73705 72.38841 85.54977
[5] 76.25614 68.55705
```
head(grades$VectorGrade)
### D

## 3. Parallelize that!

### A

### B

### C
