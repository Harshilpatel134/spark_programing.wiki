[Document](https://github.com/Harshilpatel134/spark_programing/tree/master/Lab3/Document)
<br>
[Scource](https://github.com/Harshilpatel134/spark_programing/tree/master/Lab3/Scource)
<br>
[video](https://youtu.be/i_1GbCE_qSI)
***
Name:Harshil Patel<br>
class id:8
***
# part 1 Finding  Facebook  common friends
in this we have to write a map reduce program using sprak to find facebook common friends.
# input
input data is given in this format
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/1input.PNG)
# code
1)Read every line them split by " ". <br>
2)Create forward users friends list and reverse list then Union both. <br>
3)Group data by keys. <br>
4)Reduce results by finding out intersection of the fiends to find out common friends. <br>
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/1qcode.PNG)
# output
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/1output.PNG)
# part 2 Spark Data Frames
for this part i am using the data releated to worldcupmatches
# code
in this i am loading the data in dataframe and running 10 query on it.
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2qcode.PNG)
# load data
loading data and creating temp views.
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2loaddata.PNG)
## query1 showing data like stage, Stadium, City, Attendance, MatchID(20 rows)
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q1.PNG)
## query2 showing data like Stage, Stadium, City(20 rows)
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q2.PNG)
## query3 showing data like year, Country, Winner of worldcups
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q3.PNG)
## query4 showing union of above two query
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q4.PNG)
## query5 showing data where goalscored>100
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q5.PNG)
## query6 showing data where Stage LIKE 'Final' AND Home_Team_Initials LIKE 'ENG'
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q6.PNG)
## query7 finding the average goals scored by grouping home_team_name
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q7.PNG)
## query8 showing data like Stage, Stadium, City,home_team_name(20 rows)
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q8.PNG)
## query9 showing name of stadium
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q9.PNG)
## query10 match count played by country
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q10.PNG)
# Rdd
convert the data frame to rdd and running few query on it.
![](https://github.com/Harshilpatel134/spark_programing/blob/master/Lab3/Document/2q2code.PNG)