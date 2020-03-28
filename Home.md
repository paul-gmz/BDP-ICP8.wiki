# ICP8 (Apache Spark)
## Introduction
Apache spark is an analytics engine for Big Data processing which includes build in modules for streaming, SQL, machine learning, graph processing. In this ICP, we installed Sprak and solved two problems, word count & secondary sorting, utilizing various spark transformations and actions.
### Input
WordCount Problem
* In this problem, we counted the number of words that start with 'h'. First, we read each line in the input text file and split by space. Then I use filter transformation to filter the words that start with 'h'. I also used aggregateByKey transformation to get the sum of each words. Afterwards, using sortBy action I sorted the words by values in descending order and using count action I counted the number of records(words that start with 'h'). As per requirements, I have used 2 of my own transformations and 2 of my own actions in this solution.
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/1.PNG)
 
### Output
WordCount Problem
* Output displays that there were only 3 words that start with 'h'. It is also sorted by the values.
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/output2.PNG)
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/output1.PNG)
## Limitation/Issues
## References
https://spark.apache.org/docs/latest/rdd-programming-guide.html
https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html

