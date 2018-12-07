[Document](https://github.com/Harshilpatel134/spark_programing/tree/master/Lab1/Document)
<br>
[Scource](https://github.com/Harshilpatel134/spark_programing/tree/master/Lab1/Scource)
***
Name:Harshil Patel<br>
class id:8
***
# Descrpition
lab1 is divide in two part 
1)facebook common friend
2)avg. reponse time
we have to write map-reduce program for both the task.
# part 1
Finding facebook common friends<br>
implementing map-reduce for the given task
# mapper
key:<friend1,friend2> <br>
value:<list of friends> <br>
first i will create key-value pair and then sort it. 
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/map1.PNG)
# reducer
in reducer part we will read common friend of both friend and compare it to find common friends.<br>
then print the keyvalue pair as final output.
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/reduce1.PNG)
# flow diagram
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/flow.png)
# input
input file will contain details of friend list<br>
a-> c d e <br>
this means A is friend of C,D,E.<br>
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/input.PNG)
# output
A C -> B D means A and C has common friend B,D.
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/ouput1.PNG)
# part 2
Write a Map-Reduce program to find the average response time from multiple log files.
# mapper
key:term <br>
value: response time 
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/map2.PNG)
# combiner
combiner will take input from mapper and loop through each value to calculate avg. response time.
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/combiner.PNG)
# reducer
will take input from cobiner and emit final key value pair (term,avg. response time)
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/reducer2.PNG)
# input
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/input2.PNG)
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/input21.PNG)
# output
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab1/Document/output2.PNG)