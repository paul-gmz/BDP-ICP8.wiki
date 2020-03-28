# ICP8 (Apache Spark)
## Introduction
Apache spark is an analytics engine for Big Data processing which includes build in modules for streaming, SQL, machine learning, graph processing. In this ICP, we installed Sprak and solved two problems, word count & secondary sorting, utilizing various spark transformations and actions.
### Input
WordCount Problem
* In this problem, we counted the number of words that start with 'h'. First, we read each line in the input text file and split by space. Then I use filter transformation to filter the words that start with 'h'. I also used aggregateByKey transformation to get the sum of each words. Afterwards, using sortBy action I sorted the words by values in descending order and using count action I counted the number of records(words that start with 'h'). As per requirements, I have used 2 of my own transformations (filter & aggregateByKey) and 2 of my own actions (sortBy, count) in this solution.
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/1.PNG)

Secondary sorting
* In this problem, I used secondary sort techniques to sort the values in the reduce phase. First, we read each line and split by comma. Then I used map to create a new key value pairs ((year_month,temp), temp). I used groupByKey to group all the values for each key, for example, (2000_11, (20, 30, -40)). But at this stage, all the values are not sorted. In order to sort by values, I used map to covert all the values into a list and then used sortBy to sort in descending order.
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/2.PNG)
### Output
WordCount Problem
* Output displays that there were only 3 words that start with 'h'. It is also sorted by the values.
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/output2.PNG)
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/output1.PNG)

Secondary sorting
* Output displays there were 2 records in 2 partitions and values are sorted in descending order.
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/output4.PNG)
![](https://github.com/paul-gmz/BDP-ICP8/blob/master/Documentation/output3.PNG)

## Limitation/Issues
I encountered some issues during Spark installations. It was probably because of uncompatible versions. However, after all the issues with that have been resolved, it was quite smooth. In secondary sorting, I sorted the values in memory which is only acceptable for limited number of values as we may get "run out of memory" exception. We should use the 2nd approach as mentioned in the 2nd reference to overcome this limitation.

## References
* https://spark.apache.org/docs/latest/rdd-programming-guide.html
* https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html

