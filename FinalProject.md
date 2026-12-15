# Final Project #


The four Garmin sleep JSON files used in this analysis are included in this repository.
```R
library(jsonlite)

files <- list.files(
  path = ".",
  pattern = "sleepData\\.json$",
  full.names = TRUE
)
length(files)

```
## Importing and Combining JSON Files
```R

garmin <- list()
for (file in files) {
    data <- fromJSON(file, simplifyVector = FALSE)
    garmin <- c(garmin, data)
}
 
length(garmin)

```

## Filter incomplete records
```R
valid_nights <- list() 
for (night in garmin) {
if (!is.null(night$sleepScores)) {
       valid_nights <- c(valid_nights, list(night))
    }
 }
length(valid_nights)
# [1] 314
```
## Extract variables and clean data

The relevant sleep measurements were extracted and organized into a data frame. Sleep duration was converted from seconds to hours, and incomplete records were removed.
```R
sleep_data <- data.frame()

for (night in valid_nights) {
    score <- night$sleepScores$overallScore
    date <- night$calendarDate
    stress <- night$avgSleepStress

    hours <- (night$deepSleepSeconds +
              night$lightSleepSeconds +
              night$remSleepSeconds) / 3600

    if (length(score) > 0 && length(hours) > 0 &&
        length(stress) > 0 && length(date) > 0) {

        sleep_data <- rbind(sleep_data,
                            data.frame(date, score, hours, stress))
    }
}

sleep_data <- na.omit(sleep_data)
```
## Checking the cleaned data

The final data frame contained 309 unique nights, with no duplicate dates.

```R
head(sleep_data)

nrow(sleep_data)

range(sleep_data$date)

sum(duplicated(sleep_data$date))
```
## Statistical analysis

```R
cor(sleep_data$score, sleep_data$hours)

cor(sleep_data$score, sleep_data$stress)
```

Sleep duration correlation: 0.5220645

Sleep stress correlation: -0.7338253

## Sleep duration Scatterplot
```R
plot(sleep_data$hours,
     sleep_data$score,
     main = "Sleep Duration vs. Sleep Score",
     xlab = "Sleep Duration (Hours)",
     ylab = "Sleep Score",
     pch = 19,
     col = "pink")

abline(lm(score ~ hours, data = sleep_data),
       col = "black", lwd = 2)
```
## Sleep stress scatterplot
``` R
plot(sleep_data$stress,
     sleep_data$score,
     main = "Sleep Stress vs. Sleep Score",
     xlab = "Sleep Stress",
     ylab = "Sleep Score",
     pch = 19,
     col = "pink")

abline(lm(score ~ stress, data = sleep_data),
       col = "black", lwd = 2)

```
## Correlation heatmap
```R
cor_matrix <- cor(sleep_data[, c("score", "hours", "stress")])

heatmap(cor_matrix,
        Rowv = NA,
        Colv = NA,
        scale = "none",
        col = colorRampPalette(c("red", "white", "green"))(100),
        breaks = seq(-1, 1, length.out = 101),
        cexRow = 0.7,
        cexCol = 0.7,
        main = "Sleep Correlation Heatmap")

````
## Computational efficiency
```R
system.time({
    garmin <- list()

    for (file in files) {
        data <- fromJSON(file, simplifyVector = FALSE)
        garmin <- c(garmin, data)
    }
})
# user  system elapsed 
#  0.003   0.001   0.008 

```
## Note 
### Usage Instructions

1. Download all four Garmin sleep JSON files included in this repository.
2. Open RStudio and set the working directory to the folder containing the JSON files.
3. Install the jsonlite package if necessary using install.packages("jsonlite").
4. Copy and execute the R code blocks provided in this document in sequential order.
5. Review the cleaned dataset, correlation coefficients, scatterplots, and correlation heatmap.

### Data Availability

All four Garmin sleep JSON files used in this project are included in this repository. These files contain the 327 raw records used to produce the final cleaned dataset of 309 unique nights.

