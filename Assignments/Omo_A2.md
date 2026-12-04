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

### B

### C

### D

## 3. Parallelize that!

### A

### B

### C
