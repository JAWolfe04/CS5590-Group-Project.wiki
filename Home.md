* [Proposal](#Proposal)
* [Increment 1](#Increment-1)
* [Increment 2](#Increment-2)

# Proposal
## Project Title
Analysis of Coronavirus Tweets and Political Tweet Traits

## Team Details
### Team 1
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Acikgoz, Mehmet</td>
        <td>ma96f@mail.umkc.edu</td>
        <td>acikgozmehmet</td>
        <td>1</td>
    </tr>
    <tr>
        <td>Attaluri, Lalith Chandra</td>
        <td>la4kf@mail.umkc.edu</td>
        <td>LalithChandraAttaluri</td>
        <td>4</td>
    </tr>
    <tr>
        <td>Karumanchi, Pranitha Saroj</td>
        <td>pkt59@mail.umkc.edu</td>
        <td>pranithakarumanchi99</td>
        <td>7</td>
    </tr>
    <tr>
        <td>Wolfe, Jonathan Andrew</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>17</td>
    </tr>
</table>

## Motivation

## Significance

## Objectives
Perform an analysis of streaming twitter data. Data will be collected using hadoop and transferred to Hive using Sqoop for filtering. Data will be filtered to remove entries such as deleted tweets and refine tweets to remove retweets, replies and some languages. After the data has been filtered, it will be processed using Spark and GraphX to perform geotagging, bot detection, sentiment analysis and hashtag word relationships.

## Features


# Increment 1
## Team Details
### Team 1
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
        <th>Contribution</th>
    </tr>
    <tr>
        <td>Acikgoz, Mehmet</td>
        <td>ma96f@mail.umkc.edu</td>
        <td>acikgozmehmet</td>
        <td>1</td>
        <td>MapReduce Framework</td>
    </tr>
    <tr>
        <td>Attaluri, Lalith Chandra</td>
        <td>la4kf@mail.umkc.edu</td>
        <td>LalithChandraAttaluri</td>
        <td>4</td>
        <td>Sentiment Analysis in Hive</td>
    </tr>
    <tr>
        <td>Karumanchi, Pranitha Saroj</td>
        <td>pkt59@mail.umkc.edu</td>
        <td>pranithakarumanchi99</td>
        <td>7</td>
        <td>Visualization using tableau</td>
    </tr>
    <tr>
        <td>Wolfe, Jonathan Andrew</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>17</td>
        <td>Loading json data into Hive, Collected data</td>
    </tr>
</table>

## Twitter Analysis with Hive and Map-Reduce Frameworks

### Dataset
[Dataset](https://github.com/JAWolfe04/CS5590-Group-Project/tree/master/Project%20Input%20Tweets)  
Twitter makes public Tweets and replies available to developers, and allow developers to post Tweets via API. Developers can access Tweets by searching for specific keywords, or requesting a sample of Tweets from specific accounts. These endpoints can easily be used by people to identify, understand and counter misinformation around public health initiatives.

We collected tweets on the topic “coronavirus” and saved them to files to perform further analysis with Hive and Map-Reduce Framework. 

The data we collected for the "coronovirus" pandemice is huge, so processing it in traditional manner does not seem to be possible. Thus we decided to use perform our analysis Hadoop Distributed File System to help us better understand the  problem.

### Detail Design of Features

### MapReduce Framework:
One of the questions we had in our mind to find out the people tweeting more than others. In order to figure out the people who are using tweeter, we decided to build a framework which can enable us to work with huge data set. Thus, we employed a java-based Map Reduce framework to perform the analysis required for finding the trends in Tweeters. 

As we all know, a tweet object has the user object which contains information about the owner of the tweet. We decided to create a design which will help us find out the number of tweets by user within a time interval. For doing it, we used java-json library in the framework in addition to default cloudera hadoop distributed filesystem. 


**Algorithm**

So, in order to find the top trends in tweeters in a given snapshot, we would need to:
1. Process all tweets and parse out tokens with "user.id_str"
2. Count all the 'user.id_str's.
3. Find out top n 'user.id_str's by sorting them.


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_09_53.png)

[Please click on the link to reach to the source code.](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/SourceCode/MapReduce/TrendsTweeter.java)

## Implementation

In order to perform this analysis we created 2 separate Map-Reduce jobs; first one covering from step-1 and step-2, and the second one covering  step-3 and step-4.

**Step 1: Mapper**

After distributing the data to the clusters, each tweet is tokenized and then de-serialized into tweet objects. Finally, the "user.id_str" which is the owner of the tweet is mapped into key-value pairs..

**Step2: Reducer**

1. At this step, reducer reduces same user.id_str and sum-up the total to get the aggregate results.

2. Reducer  determines the total number of tweets by each user.id. It creates an output which is sorted by key values (user.id_str) as in the mapping phase the shuffle and sort step sorts them alphabetically on the basis of keys.


To get the desired output of sorting the result on the basis of number of occurrences of each user.id, each key-value pair has to be to be sorted on the basis of values. So we decided to pass this output to second Map-Reduce job which swaps the key and the value and then performs sorting.

**Step 3: Mapper 2**

In the second mapper phase, we tokenize the input and then jsut swapped them [put 2nd token (the number) as key and 1st token (user.id) as value.] While mapping it shuffles and sorts on the basis of keys.

**Step 4: Reducer 2**

Since the sorting of the keys by default is in ascending order, and we used a Comparator in mapper to get the desired listings. Reducer-2 swaps back the desired result again, namely user.id and occurrences.

## Preliminary Results and Test

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_20_26.png)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_05_51.png)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_13_17.png)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_16_56.png)

### Test

In order to check the result, we created another java application. We realized that our Map-reduce job gives the correct results. 

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/TestTrendsTweeter.png)

[Please click on the link to reach to the code](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/SourceCode/MapReduce/TestTrendsTweeter.java)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/CrossValidation.png)

## Sentiment Analysis of Tweets in Hive:
Here we are intended to perform Sentiment Analysis on tweets which we have extracted from Twitter using hive. 

As the tweets extracted from twitter are in JSON format the biggest challenge we face here is to load the JSON data into Hive. To acheive this purpose we will utilise Hive JSON SerDe. We have to download hive-hcatalog-core-1.1.0-cdh5.8.0.jar.

Here is the URL to download the jar.
https://repository.cloudera.com/cloudera/cloudera-repos/org/apache/hive/hcatalog/hive-hcatalog-core/1.1.0-cdh5.8.0

Once the jar is downloaded we have to extract the jar and add the jar to Hive usig the below command.

`ADD JAR hive-hcatalog-core-1.1.0-cdh5.8.0`

### Step 1:
Once we add jar to Hive we will create a table to store the tweets in Hive. Also in order to store the data into Hive initially we have to add our extracted_tweets.json file into HDFS under the directory '/user/twitter1'.

### Step 2:
To perform sentiment analysis we just require Tweet ID and text in the tweet.  Hence we will create two columns in our table that will store Tweet ID and Tweet text. Please find the below query with which we will create our required table.

`create external table extracted_tweets(id BIGINT,full_text STRING) ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe' LOCATION '/user/twitter1';`

Please find the description of the table in the below screenshot.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Documentation/Sentiment_Analysis_Hive/1.PNG)

### Step 3:
The next step is to split the words in full_text column. This can be acheived by using an User Defined Function called split(). split() function will split the tweets text into words based on the delimeter we specify and returns the array of words. Here we will use space as delimeter. We will create a new table to store the array of words and tweet ID. Please find the below query with which we will create our required table.

`create table words_array as select id as id,split(text,' ') as array_words from extracted_tweets;`

Please find the output in the below screenshot.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Documentation/Sentiment_Analysis_Hive/2.PNG)

### Step 4:
The next step is to make each word in the array as new row. To acheive this purpose we will use an User defined table generating function explode(). This function each element in an array and creates a new row. Please find the below query which will generate the required table.

`create table each_word as select id as id,word_row from words_array LATERAL VIEW explode(array_words) w as word_row;`

Please find the output in the below screenshot.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Documentation/Sentiment_Analysis_Hive/3.PNG)

### Step 5:
In order to perform sentiment analysis we need a reference table that contains dictionary words rated based on their meaning. To serve this purpose we will download AFINN dictonary that comprises of 2500 words that are rated on the band of +5 to -5 based on their meaning. We will download the dictionary from the below URL.

http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010.

Once we dowload the AFINN dictionary we have to create a table and push the data into the table to make our reference for sentiment analysis. Please find the below query that creates our required table.

`create table afinn_dictionary(word string,word_rating int) ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t';`

Once the table is created we have to laod data into the table using the below query.

`load data local inpath '/home/Cloudera/Downloads/AFINN.txt' into afinn_dictionary;`

Please find the screenshot that shows the description of the afinn_dictionary.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Documentation/Sentiment_Analysis_Hive/4.PNG)

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Documentation/Sentiment_Analysis_Hive/5.PNG)

### Step 6:
The next is to join the afinn_dictionary table and each_word table so that words in each_word table is assigned rating based on the word rating in afinn_dictionary table. Please find the query which will serve the purpose.

`create table join_words as select each_word.id,each_word.word_row,dictionary.word_rating from each_word LEFT OUTER JOIN afinn_dictionary ON(each_word.word_row =dictionary.word);`

### Step 7:
Once we perform the rating to the words in tweet's text then we have to calaculate the rationg for each tweet. For this we can calaculate the average of ratings to all the words which belong to one single tweet ID so that we can get the rating of each tweet. Please find the below query that serves our purpose.

`select id,AVG(word_rating) as tweet_rating from join_words GROUP BY join_words.id order by tweet_rating DESC;`

By sortng the tweets based on their rating we can bring the positive tweets on to the top. Please find the below screenshot that shows the output of our sentiment analysis.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Documentation/Sentiment_Analysis_Hive/6.PNG)
### References
## **Visualization:**
Tableau is a Data Visualisation tool that we are going to use for this project. It helps create interactive graphs and charts in the form of dashboards and worksheets to gain more insight. 
We will link Tableau to the data source to get started working with Tableau. Tableau is compatible with a great many sources of data.The data sources supported by Tableau appear. Excel, text file, relational database or even on server are some widely used sources of data. You can also connect to a cloud storage provider such as Google Analytics, Amazon Redshift, etc. Tableau Desktop's launch screen highlights available data sources that you can also connect to. 


## **Steps **
Import the data from the computer into tableau workspace.


The sheets, namely tweets, id, and likes, will become available under the Sheets tab for example. We're only going to concentrate on the tweets info, however. Double click on the Sheet of tweets and it opens like a spreadsheet.

We note that the first three rows of data looks a bit different and is not in the format you like. We use Data Interpreter here, which is also present under Sheets Tab. We get a nicely lined page, by clicking on it.

1. [About Twitter’s APIs](https://help.twitter.com/en/rules-and-policies/twitter-api)
2. [User object - Twitter Developers](https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/user-object)
3. [JSON-java](https://github.com/stleary/JSON-java)
4. [Processing JSON using java Mapreduce](https://stackoverflow.com/questions/26659753/processing-json-using-java-mapreduce)
5. [Using Map Reduce to find the twitter trends](https://anirudhbhatnagar.com/2013/05/08/using-map-reduce-to-find-the-twitter-trends/amp/)

# Increment 2
At this point, the project was divided into a part A and Part B, each containing 2 members of the team. This report is part A.  
[Part B Link]()  

