Welcome to the UnemploymentForecasting wiki!

![Claims Graph](https://github.com/jessicachitkuer/UnemploymentForecasting/blob/main/Michigan%20Jobless%20Claims.pdf)

The initial claims series is an important economic indicator for several reasons.

First, it’s weekly. Many other indicators are updated much less frequently: For example, nonfarm payroll data are monthly, and gross domestic product data are quarterly. Second, there’s a short collection lag because we implemented a backend scraper to source data in a timely manner. One week’s data become public information only five days after that week is complete. The number for April 4 was made available April 9, and the number for April 11 was made available April 16.

The underlying data are tabulated and released by the U.S. Department of Labor from reports provided by each state’s unemployment insurance program office. Data typically reported in the news have been filtered by the Department of Labor to remove “seasonal effects.” Deseasonalized data usually peak with the start of each new year, in part because many seasonal holiday jobs have come to an end. This project uses raw, deseasonalized data.

A person’s claim for UI doesn’t necessarily mean that person will receive unemployment benefits, but only that they are seeking benefits.The unemployment rate is calculated from a different data set, which is based on monthly surveys of households. To be considered unemployed, one must not have worked in a number of weeks but must be seeking employment. Thus, one could be considered unemployed even if they had not applied for UI benefits for their current unemployment spell, perhaps because they did not have a job covered by UI insurance.