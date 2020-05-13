# Part A - Analysis and Analytics of Coronavirus Tweets and Political Tweet Traits
## Team Details - Team 1A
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
        <td>Wolfe, Jonathan Andrew</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>17</td>
    </tr>
</table>

## Motivation
Twitter makes public Tweets and replies available to developers, and allow developers to post Tweets via API. Developers can access Tweets by searching for specific keywords, or requesting a sample of Tweets from specific accounts. These endpoints can easily be used by people to identify, understand and counter misinformation around public health initiatives.

We collected tweets on the topic “coronavirus” and saved them to files to perform further analysis with Map-Reduce, Hive and Spark Framework.

The data we collected for the "coronovirus" pandemice is huge, so processing it in traditional manner does not seem to be possible. Thus we decided to perform our analysis in Hadoop Distributed File System to help us better understand the problem.

## Introduction

The advances in science and technology have made the modern lifestyle more interactive with people through social media such as Twitter. With the advances in technology, people started to be more active in Twitter by sharing their ideas, criticism, support. It has become a new way for people to communicate among themselves in addition to actual use cases in business, marketing, and education etc.

Besides this personal use of Twitter, it also provides valuable information about the global threats such as COVID19 pandemic. We believe that Twitter messages provide instant pictures of threat that will shed light to unseen part of the pandemic. 

## Background
Twitter has been analyzed countless times involving numerous types of statistical interpretations. We have decided to look at the features of tweets with #Coronavirus in English and implement various queries on this dataset. In addition, we will extend past works analyzing political tweets and learn how features of tweets relate to its likelihood of being political([1](https://www.people-press.org/2019/10/23/national-politics-on-twitter-small-share-of-u-s-adults-produce-majority-of-tweets/),[2](https://knightfoundation.org/articles/polarization-in-the-twittersphere-what-86-million-tweets-reveal-about-the-political-makeup-of-american-twitter-users-and-how-they-engage-with-news/)).

The work presented in this document is an extension of the previous work (Increment-1). The previous work included analysis of data set, implementing Map-Reduce to get some insight of the data and sentiment analysis in Hive.

With the work in Phase 2, some extra analyses are performed in SparkSQL and visualized by cutting edge technologies available. With the in-depth analysis of data set, a classification model is going to be built by finding the correlation between some fields in the schema of data set. 

## Model
 The flow of the model starts with creation of Twitter Developer account to query the Twitter data. The Twitter data is collected with the Twitter4j library by selecting tweets with the #Coronavirus and in the "English" language. This approach saves valuable time in cleaning the data. Then the data is stored in HDFS file system for further analysis. A set of Map-Reduce algorithm is implemented in order to get the preliminary insight of the data which will be used in the modelling part of the flow.

![Flow Diagram](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/flowDiagram.jpg)

## Dataset
The dataset used is not shared here as it would be a violation of the terms of service. The data set used in this project is collected on between 2.30-6.51 UTC on March 14. The data set contains 199,924 tweets. The data was collected with one tweet in json format per line. There are numerous keys in the tweet but we are only interest in the time the tweet was created(created_at), the full text of the tweet(full_text), the time the user created their Twitter account(user.created_at), the amount of times the tweet has been retweeted(retweet_count), the amount of followers the user has(user.follower_count), the amount of friends the user has(user.friend_count), the amount of groups the user is subscribed(user.listed_count) and the tweet identifier(id).

## Analysis of data
### a. Preliminary Data Analysis with Map-Reduce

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


We also contributed to data cleaning and preparation for the **Sentiment Analysis of Tweets in Hive** by preparing scripts to load data in Hive. This part of the work is given in details in Part B of the project.


### b. Detailed Data Analysis with Spark

As we all know, Hadoop and the MapReduce frameworks have been around for a long time now in big data analytics. But these frameworks require a lot of read-write operations on a hard disk which makes it very expensive in terms of time and speed. 

Apache Spark is the most effective data processing framework in enterprises today. It’s true that the cost of Spark is high as it requires a lot of RAM for in-memory computation but it’s still a hot favorite among Data Scientists and Big Data Engineers.

Spark SQL is an amazing blend of relational processing and Spark’s functional programming. It provides support for various data sources and makes it possible to make SQL queries, resulting in a very powerful tool for analyzing structured data at scale.

Here are some of the Spark SQL features:

* Query Structure Data within Spark Programs
* Compatible with Hive
* One Way to Access Data
* Performance and Scalability
* User-Defined Functions

We used the following queries in SparkSQL in order to better understand the data that will eventually help us in building the model. We used some other cutting edges tools such as pandas, matplotlib in addition to Apache Spark.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/analysis.png)

[Source code for analysis](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/SourceCode/analysis.py)

    spark = SparkSession.builder.appName("Twitter PySpark Application").master("local[*]").getOrCreate()
    spark.sparkContext.setLogLevel("ERROR")
    tweetsDF = spark.read.json("all.txt", multiLine=False)
    tweetsDF.createOrReplaceTempView("table")

#### 1. Top 10 Countries where Twitter messages are tweeted.
The countries which Tweets are coming from is important because, it shows the countries which are struggling with the COVID19 pandemic. It also provides information people's feelings about the pandemic. When we analyze the data USA being the first country; India, Australia and Great Britain are the next countries. 

```scala
    number_of_tweets_from_null_country = sum(spark.sql("SELECT COUNT(*) as count FROM table WHERE place.country_code IS NULL").collect()[0])
    tweets_from_country = spark.sql("SELECT place.country_code, COUNT(*) AS count FROM table WHERE place.country_code IS NOT NULL GROUP BY place.country_code ORDER BY count DESC")

    x = tweets_from_country.toPandas()["country_code"].values.tolist()[:10]
    number_of_tweets_from_country = tweets_from_country.toPandas()["count"].values.tolist()
    y = number_of_tweets_from_country[:10]

    print('number of all tweets', sum(number_of_tweets_from_country) + number_of_tweets_from_null_country)  # To test

    plt.rcParams.update({'axes.titlesize': 'small'})
    plt.barh(x, y, color='red')
    plt.title("Top 10 Country Codes Available In Tweets")
    plt.ylabel("Countries")
    plt.xlabel("Number of Tweets")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/country.png)

#### 2. Tweets Distribution in USA 
This shows where the tweets most often originate in the collected data. The primary source of tweets is California and the second most common is unspecified states. It is worth noting that geographical data only represents 1% of all tweets.
```scala
    tweets_from_USA = spark.sql("SELECT user.location, COUNT(*) AS count FROM table WHERE user.location LIKE '%USA%' GROUP BY user.location ORDER BY count DESC")
    labels = tweets_from_USA.toPandas()["location"].values.tolist()[:10]
    sizes = tweets_from_USA.toPandas()["count"].values.tolist()[:10]
    explode = (0.1, 0, 0, 0, 0, 0, 0, 0, 0, 0)  # only "explode" the 1st slice
    fig1, ax1 = plt.subplots()
    ax1.pie(sizes, explode=explode, labels=labels, autopct='%1.1f%%', shadow=False, startangle=90)
    ax1.axis('equal')  # Equal aspect ratio ensures that pie is drawn as a circle.

    plt.title("Tweets Distribution in USA")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/Tweets_Distribution_in_USA.png)

#### 3. Top 10 Tweeters 
The top tweeters are accounts that have tweets that occur most often in the data set. This clearly shows a few account are tweeting much more often and tweet frequently enough for us to believe they are Twitter bots. Sometimes the user name can reveal more about these accounts and some are clearly marked as bots.
```scala
    tweets_dist_person = spark.sql(Select  user.id_str, COUNT(user.id_str) AS count from table WHERE user.id_str is not null GROUP BY user.id_str ORDER BY count DESC")
    x = tweets_dist_person.toPandas()["id_str"].values.tolist()[:10]
    y = tweets_dist_person.toPandas()["count"].values.tolist()[:10]

    figure = plt.figure()
    axes = figure.add_axes([0.35, 0.1, 0.60, 0.85])
    plt.barh(x, y, color='blue')
    plt.title("Top 10 Tweeters")
    plt.ylabel("User id")
    plt.xlabel("Number of Tweets")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/people_tweets_most.png)

####  4. Top 10 People Who Have Most Friends
Friends on Twitter follow each other and generally have more involvement to become friends than a follower.
```scala
    friendsCountDF = spark.sql("select user.screen_name, user.friends_count  AS friendsCount from table where (user.id_str, created_at) in (select user.id_str, max(created_at) as created_at from table group by user.id_str ) ORDER BY friendsCount DESC")
    x = friendsCountDF.toPandas()["screen_name"].values.tolist()[:10]
    y = friendsCountDF.toPandas()["friendsCount"].values.tolist()[:10]

    figure = plt.figure()
    axes = figure.add_axes([0.3, 0.1, 0.65, 0.85])
    plt.rcParams.update({'axes.titlesize': 'small'})
    plt.barh(x, y, color='green')
    plt.title("Top 10 People Who Have Most Friends")
    plt.ylabel("Screen Name")
    plt.xlabel("Number of Friends")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/people_with_most_friends.png)

#### 5. Hashtags Distribution
Since we collected data around the #Coronavirus, we decided to separate hashtags by case as well to see if there is any interesting patterns.
```scala
    hashtagsDF = spark.sql("SELECT hashtags, COUNT(*) AS count FROM (SELECT explode(entities.hashtags.text) AS hashtags FROM table) WHERE hashtags IS NOT NULL GROUP BY hashtags ORDER BY count DESC")

    labels = hashtagsDF.toPandas()["hashtags"].values.tolist()[:10]
    sizes = hashtagsDF.toPandas()["count"].values.tolist()[:10]
    fig1, ax1 = plt.subplots()
    ax1.pie(sizes, labels=labels, autopct='%1.1f%%', shadow=False, startangle=90)
    ax1.axis('equal')  # Equal aspect ratio ensures that pie is drawn as a circle.
    plt.title("Hashtags Distribution")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/hashtags_distribution.png)

#### 6. Tweet Distribution according to time-Time series
This revealed that people tweeted frequently, nearly 1000 tweets per minute about the coronavirus. It is also worth noting that at this point the Dow-Jones stock had dropped nearly 10,000 points, which might have caused more tweets.
```scala
    tweet_distributionDF1 = spark.sql("SELECT SUBSTRING(created_at,12,5) as time_in_hour, COUNT(*) AS count FROM table GROUP BY time_in_hour ORDER BY time_in_hour ")
    from pyspark.sql import functions as F
    tweet_distributionDF = tweet_distributionDF1.filter(F.col("count") > 2)

    x = pandas.to_numeric(tweet_distributionDF.toPandas()["time_in_hour"].str[:2].tolist()) + pandas.to_numeric(
        tweet_distributionDF.toPandas()["time_in_hour"].str[3:5].tolist()) / 60
    y = tweet_distributionDF.toPandas()["count"].values.tolist()

    tick_spacing = 1
    fig, ax = plt.subplots(1, 1)
    ax.plot(x, y)
    ax.xaxis.set_major_locator(ticker.MultipleLocator(tick_spacing))

    plt.title("Tweets Distribution By Minute")
    plt.xlabel("Hours (UTC)")
    plt.ylabel("Number of Tweets")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/tweets_distributionPerMinute.png)

#### 7. Top 10 Devices Used in the Tweets
This shows that people clearly tweet from their phones and not much from other means.
```scala
    df = spark.sql("SELECT source, COUNT(*) AS  total_count FROM table WHERE source IS NOT NULL GROUP BY source ORDER BY total_count DESC")
    first = df.toPandas()["source"].str.index(">") + 1
    last = df.toPandas()["source"].str.index("</a>")

    text = df.toPandas()["source"].values.tolist()[:10]
    x = []
    for i in range(len(text)):
        x.append(text[i][first[i]:last[i]])

    y = df.toPandas()["total_count"].values.tolist()[:10]

    figure = plt.figure()
    axes = figure.add_axes([0.3, 0.1, 0.65, 0.85])
    plt.barh(x, y, color='blue')
    plt.ylabel("Device name")
    plt.xlabel("Number of Devices")
    plt.title("Top Devices Used in the Tweets")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/devices.png)

#### 8. Tweets by Verified & Unverified Users
Verified users are accounts that have applied for verification and Twitter has deemed worthy to verify. Generally this status is reserved for celebrities, politicians and organizations.
```scala
    verified_usersDF = spark.sql("SELECT user.verified, COUNT(*) AS count FROM table  GROUP BY user.verified ORDER BY user.verified ASC")

    labels = verified_usersDF.toPandas()["verified"].values.tolist()[:2]
    sizes = verified_usersDF.toPandas()["count"].values.tolist()[:2]
    explode = (0, 0.1)  # only "explode" the 2nd slice (i.e. 'Hogs')
    fig1, ax1 = plt.subplots()
    ax1.pie(sizes, explode=explode, labels=labels, autopct='%1.1f%%', shadow=False, startangle=90)
    ax1.axis('equal')  # Equal aspect ratio ensures that pie is drawn as a circle.
    plt.title("Tweets by Verified & Unverified Users")
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/verified_users.png)


### Sentiment Analysis

The AFINN lexicon is perhaps one of the simplest and most popular lexicons that can be used extensively for sentiment analysis. AFINN is basically a list of words rated with an integer value between minus five (negative) and plus five (positive) and zero (neutral). Before we use the python Afinn library for determining sentiment in the tweets, we cleared the special characters, emojis, RT and web sites links and used the cleared text to get the score in sentiment analysis. 

```python
    import re
    from afinn import Afinn
    df = tweetsDF.select("full_text").toPandas()
    afinn = Afinn()
    positive = 0;
    neutral = 0
    negative = 0;
    for i in range(len(df)):
        txt = df.loc[i]["full_text"]
        txt = re.sub(r'@[A-Z0-9a-z_:]+', '', str(txt))  # replace username-tags
        txt = re.sub(r'^[RT]+', '', str(txt))  # replace RT-tags
        txt = re.sub('https?://[A-Za-z0-9./]+', '', str(txt))  # replace URLs
        txt = re.sub("[^a-zA-Z]", " ", str(txt))  # replace hashtags
        df.at[i, "full_text"] = txt
        sentiment_score = afinn.score(txt)
        if sentiment_score > 0:
            positive = positive + 1
        elif sentiment_score < 0 :
            negative = negative + 1
        else:
            neutral = negative + 1

    labels = ["Positive" , "Negative", "Neutral"]
    sizes = [positive, negative, neutral]
    explode = (0, 0.1, 0)  # only "explode" the 2nd slice (i.e. 'Hogs')

    fig1, ax1 = plt.subplots()
    ax1.pie(sizes, explode=explode, labels=labels, autopct='%1.1f%%', shadow=False, startangle=90)
    ax1.axis('equal')  # Equal aspect ratio ensures that pie is drawn as a circle.
    plt.title("Sentiment Analysis")
    plt.savefig(plots_folder + filename + ".png", dpi=1200)
```

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/SentimentAnalysis.png)

### Data Pre-processing
[Map Reduce Code](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/TwitterWordCount/src/twitter/wordcount/App.java)  
[Spark Political Data Code](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/TwitterPolitical/political/src/main/java/twitter/political/App.java)  

The first step in generating a data set to use for the development of a model was to develop a list of political terms to determine if a tweet is political. To develop this list, we use Map-Reduce to make a word count and order it by the count so that the most frequent words appear on top.  
The first part of this program was a traditional Map-Reduce applied to each tweet's full text converted to lower-case and with special characters removed:
```java
private final static IntWritable one = new IntWritable(1);
private Text word = new Text();
		
@SuppressWarnings("deprecation")
@Override
public void map(Object key, Text value, Context context)
    throws IOException, InterruptedException {
    String tweet = value.toString();
    try {
        JsonObject jsonObject = new JsonParser().parse(tweet).getAsJsonObject();
        String text = jsonObject.get("full_text").getAsString();
        text = text.toLowerCase().replaceAll("[\\,\\.\\|\\(\\)\\:\\'\\?\\-\\!\\;\\#\"\\$\\d]","");
        if (text != null && text.length() > 0){
            StringTokenizer tokenizer = new StringTokenizer(text);
            while (tokenizer.hasMoreTokens()) {
                word.set(tokenizer.nextToken());
                context.write(word, one);
            }
        }
    } 
    catch (JsonSyntaxException e) {
        Logger.getRootLogger().log(Level.ERROR, tweet);
        e.printStackTrace();
    }
    catch(IllegalStateException e) {
        e.printStackTrace();
    }
}

private IntWritable result = new IntWritable();
@Override
public void reduce(Text key, Iterable<IntWritable> values, Context context) 
    throws IOException, InterruptedException {
    int sum = 0;
    for (IntWritable value : values) 
        sum += value.get();
    result.set(sum);
    context.write(key, result);
}
```
The second part of the Map Reduce sorted the word count by the count value:
```java
@Override
public void map(LongWritable key, Text value, Context context) throws IOException, InterruptedException {
    String[] wordCount = value.toString().split("\\s+");
    context.write(new LongWritable(Long.parseLong(wordCount[1])), new Text(wordCount[0]));
}

@Override
protected void reduce(LongWritable key, Iterable<Text> trends, Context context) throws IOException, InterruptedException {
    for (Text val : trends) { context.write(new Text(val.toString()), new Text(key.toString())); }
}
```

The data was processed to remove null values for select columns and dates were converted to timestamps to make the dates usable by Spark:
```java
data = data.filter("retweet_count is not null and user.followers_count is not null and "
    + "user.friends_count is not null and user.listed_count is not null and id is not null"
    + " and created_at is not null and user.created_at is not null and user.statuses_count is not null");
data = data.withColumn("created_at", to_timestamp(data.col("created_at"), "EEE MMM dd HH:mm:ss '+0000' yyyy"));
data = data.withColumn("user_created_at", to_timestamp(data.col("user.created_at"), "EEE MMM dd HH:mm:ss '+0000' yyyy"));
```
Next a column identifying if the tweet is political with a 1 and not political with a 0 was generated from a list of key words after the text had been converted to lower-case and special characters were removed using a user-defined function:
```java
sqlContext.udf().register("isPolitical", (UDF1<String, Integer>)(columnValue) -> {
    String[] triggers = {"trump", "@realdonaldtrump", "president", "government", "administration", 
        "obama", "@teamtrump", "biden", "govt", "@realdonaldtrump’s", "voted", "donald", "media", 
        "@teampelosi", "journalists", "vote", "@speakerpelosi", "democrats", "senate", "federal",
        "bipartisan", "republicans", "campaign", "maddow", "trumps", "legislation", "pres", "pelosi",
        "democrat", "representatives", "governments", "maralago", "trump’s", "dems", "economy", "@vp",
        "@reuters", "foreign", "parliamentary", "@whitehouse", "sen", "fauci", "fox", "@billdeblasio",
        "@gavinnewsom", "conspiracy", "boomer", "department"};
    if(columnValue != null && !columnValue.isEmpty()) {
        String testTrigger = columnValue.toLowerCase().replaceAll("[\\,\\.\\|\\(\\)\\:\\'\\?\\-\\!\\;\\#\"\\$\\d]","");
        for(String trigger : triggers) {
            if(testTrigger.contains(trigger)) {
                return 1;
            }
        }
    }
        	
    return 0;
}, DataTypes.IntegerType);
data = data.withColumn("political",  callUDF("isPolitical", col("full_text")));
```
Then the timestamps for the time the tweet was created and the time the user account was created were compared to get the time the account active and divide the amount of status updates for the account by this time to get the average tweets per day, then the selected data was output to a json file:
```java
data = data.withColumn("days_since_started", datediff(data.col("created_at"), data.col("user_created_at")));
data = data.withColumn("tweets_per_day", data.col("user.statuses_count") .divide(data.col("Days_since_started")));

data = data.select("id","political", "tweets_per_day", "retweet_count", "user.followers_count", 
    "user.friends_count", "user.listed_count");
data.coalesce(1).write().option("header", "true")
    .json("C:\\Users\\Jonathan\\Desktop\\Shared Folder\\Political.json");
```
The resulting word count from the Map Reduce was used to select political words and generate a data set with select data:  
[Word Count Result](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/TwitterWordCount.txt)  
[Political Dataset](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/PoliticalData.json)  
The following list consists of the selected political terms to determine if the tweet is political:
```
"trump", "@realdonaldtrump", "president", "government", "administration", 
"obama", "@teamtrump", "biden", "govt", "@realdonaldtrump’s", "voted", "donald", "media", 
"@teampelosi", "journalists", "vote", "@speakerpelosi", "democrats", "senate", "federal",
"bipartisan", "republicans", "campaign", "maddow", "trumps", "legislation", "pres", "pelosi",
"democrat", "representatives", "governments", "maralago", "trump’s", "dems", "economy", "@vp",
"@reuters", "foreign", "parliamentary", "@whitehouse", "sen", "fauci", "fox", "@billdeblasio",
"@gavinnewsom", "conspiracy", "boomer", "department"
```
  
The resulting dataset creates rows like the following:  
![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201a/Documentation/dataset_schema.png)

### Generate model with model evaluation
The input into the MLlib in Spark was the data set from the prior step, Political.json. The first step was to import the data and remove rows will null tweets_per_day:
```java
Dataset<Row> data = spark.read().json("C:\\Users\\Jonathan\\Desktop\\UMKC\\CS 5590"
    + "\\CS5590-Group-Project\\Increment 2\\Project 1a\\SourceCode\\PoliticalData.json");
    	
data = data.filter("tweets_per_day is not null");
```
Then the features were selected and the label column was designated, then split into training and testing sets:
```java
VectorAssembler assembler = new VectorAssembler()
    .setInputCols(new String[]{"tweets_per_day", "retweet_count", "followers_count", "friends_count", "listed_count"})
    .setOutputCol("features");
    	
Dataset<Row> featurized = assembler.transform(data);
    	
StringIndexer labelIndexer = new StringIndexer().setInputCol("political").setOutputCol("label");
Dataset<Row> labeledData = labelIndexer.fit(featurized).transform(featurized);

Dataset<Row>[] splits = labeledData.randomSplit(new double[] {0.7, 0.3});
Dataset<Row> trainingData = splits[0];
Dataset<Row> testData = splits[1];
```
Then a logistic regression model was made:  
```java
LogisticRegressionModel lrModel = new LogisticRegression().fit(trainingData);
    	
evaluateModel("Logistic Regression", lrModel.transform(testData));
```
Then a decision tree was generated:  
```java
 DecisionTreeClassificationModel dtModel = new DecisionTreeClassifier()
        .setLabelCol("label")
        .setFeaturesCol("features")
        .fit(trainingData);       

evaluateModel("Decision Tree", dtModel.transform(testData));
```
Next was a random forest:
```java
RandomForestClassificationModel rfModel = new RandomForestClassifier()
        .setLabelCol("label")
        .setFeaturesCol("features")
        .fit(trainingData);
        
evaluateModel("Random Forest", rfModel.transform(testData));
```
Then a Naive Bayes:
```java
NaiveBayesModel nbModel = new NaiveBayes().fit(trainingData);
        
evaluateModel("Naive Bayes", nbModel.transform(testData));
```
Finally, a Gradient-Boosted Tree:
```java
GBTClassificationModel gbtModel = new GBTClassifier()
        .setLabelCol("label")
        .setFeaturesCol("features")
        .fit(trainingData);
        
evaluateModel("Gradient-Boosted Tree", gbtModel.transform(testData));
```
Then the area under receiver operating characteristic curve, confusion matrix, accuracy, precision, sensitivity, specificity, and F1 score were used to evaluate the models and determine the best model:
```java
private static void evaluateModel(String name, Dataset<Row> predication) {
    BinaryClassificationEvaluator AUCEvaluator = new BinaryClassificationEvaluator()
       		  .setLabelCol("label")
       		  .setRawPredictionCol("prediction")
      		  .setMetricName("areaUnderROC");
    	
    long total = predication.count();
    long TP = predication.filter("label = 1 AND prediction = 1").count();
    long FN = predication.filter("label = 1 AND prediction = 0").count();
    long FP = predication.filter("label = 0 AND prediction = 1").count();
    long TN = total - TP - FN - FP;
    double accuracy = (double)(TP + TN) / total;
    double precision = TP / (double)(TP + FP);
    double sensitivity = TP / (double)(TP + FN);
    double specificity = TN / (double)(TN + FP);
    double f1 = 2 * ((precision * sensitivity) / (precision + sensitivity));
    	
    System.out.println("\n" + name + " Model:");
    	
    System.out.println("\nConfusion Matrix:");
    System.out.println("TP = " + TP + "\tFP = " + FP);
    System.out.println("FN = " + FN + "\tTN = " + TN);
    	
    System.out.println("\nAccuracy = " + accuracy);
    System.out.println("Precision = " + precision);
    System.out.println("Sensitivity = " + sensitivity);
    System.out.println("Specificity = " + specificity);
    System.out.println("F1 Score = " + f1);
    System.out.println("AUC = " + AUCEvaluator.evaluate(predication));
}
```

The results indicate that the Gradient-Boosted Tree model is the best model to use:  
![Logistic Regression Results](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1a%20AnalysisTweetsAndPoliticalTweetTraits/Documentation/ModelingWithSpark/LogisticRegressionStats.png)
![Naive Bayes Results](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1a%20AnalysisTweetsAndPoliticalTweetTraits/Documentation/ModelingWithSpark/NaiveBayesStats.png)
![Decision Tree Results](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1a%20AnalysisTweetsAndPoliticalTweetTraits/Documentation/ModelingWithSpark/DecisionTreeStats.png)  
![Random Forest Results](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1a%20AnalysisTweetsAndPoliticalTweetTraits/Documentation/ModelingWithSpark/RandomForestStats.png)
![Gradient Boosted Tree Results](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1a%20AnalysisTweetsAndPoliticalTweetTraits/Documentation/ModelingWithSpark/GradientBoostedStats.png)

## Project Management Implementation Status Report
### Responsibility (Task, Person)
**Data collection**  
1. Analysing Streaming API and Twitter Developer Access - Jonathan (100 %)

2. Data Streaming Code   - Jonathan (100 %)

3. Documentation - Mehmet (50 %) Jonathan (50 %)

**Preliminary Data Analysis**
1. Design        - Jonathan ( 50 %) Mehmet (50 %)

2. Preliminary Data Analysis with Map-Reduce -  Mehmet (100%)

3. Data cleaning and preparation for Sentiment Analysis of Tweets in Hive - Jonathan (100 %)

4. Documentation      -  Mehmet (50%) Jonathan (50%)

**Data Cleaning**
1. Data Cleaning code - Jonathan ( 70 %) Mehmet (30 %)

2. Data Merging       -  Mehmet (100%)

3. Documentation      -  Mehmet (50%) Jonathan (50%)

**Sentiment Analysis**
1. Algorithm Analysis & Design - Mehmet (100 %)
2. Coding - Mehmet (100 %)
3. Visualization - Mehmet (100 %)
4. Documentation - Mehmet (100 %)

**Data Analysis and Visualization**  
1. Algorithm Analysis & Design - Mehmet (95 %), Jonathan (5 %)
2. Coding - Mehmet (100 %)
3. Visualization - Mehmet (100 %)

**MapReduce Framework**

1. Design for Mapper, Reducer, Main - Jonathan (80 %),  Mehmet (20%)

2. Coding for Mapper  - Jonathan (100 %)

3. Coding for Reducer - Jonathan (100 %)

4. Documentation - Jonathan (100 %)

**Spark ML Implementation**
1. Design - Mehmet (50%) Jonathan (50%)

2. Coding - Mehmet (50%) Jonathan (50%)

3. Documentation - Mehmet (50%) Jonathan (50%)

## Limitations
* System size is restricted due to our laptops
* Features did not map well in model generation

## References

1. https://www.analyticsvidhya.com/blog/2020/02/hands-on-tutorial-spark-sql-analyze-data/
2. https://www.people-press.org/2019/10/23/national-politics-on-twitter-small-share-of-u-s-adults-produce-majority-of-tweets/
3. https://knightfoundation.org/articles/polarization-in-the-twittersphere-what-86-million-tweets-reveal-about-the-political-makeup-of-american-twitter-users-and-how-they-engage-with-news/

***
# Part B: CONTEXT BASED SENTIMENT ANALYSIS
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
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
</table>

## Goals and Objectives:
### Motivation:
In the data-driven competitive environment, in different sectors, such as Telecomsector, Bankingsector, Financial & Health service sectors, data handling had became vital in decision taking process. The key factors will be to handle the humongous amounts of data and get benefits from it. One of the impressive systems, use Apache Spark, which can manage big data on real time & perform various analyses.
### Objectives:
The main idea of our project is to use Spark Streaming to do ETL process & to implement  machine-learning concepts on that data in real time. Our device source is the Twitter data and we will be using the Streaming Content, which is the real time data processing, and using streaming API we'd be collecting data for a collection of specified keywords in a near real time process. Then we'd do transformations on RDD's streaming set & load data into Hive framework which is similar to ETL method. We will also be executing EDA on the twitter data while capturing data background. Our project will also highlight the Sentiment Analysis where the tweets are populated with real-time sentiments. It also describes the keyword reasons for categorizing a tweet into positive & negative sentiment.
### Significance:
For the sentiment analysis, we use an predefined ML (TextBlob) method to predict the sentiment of tweets, & based on this, we will analyze keywords that are critical to sentiment prediction & we will train the new Machine learning model with this analysis for predicting tweet feeling that will improve prediction accuracy.
### Features:
The characteristics of the project include collecting real time tweets using twitter streaming APIs, performing ETL (pre processing data, extracting required information & loading data into Hive), & use TextBlob to predict sentiment for every tweet and thereby train new Machine learning model with tweets as input and type of sentiment as output.
### Description of Dataset:
We use twitter streaming API to capture tweets on a particular collection of keywords, almost in real time. Each & every tweet is in JSON format, which are pairs with key value. It had different details about tweet such as tweet text, user who tweeted, user information, geographical location where tweet was originated, tweet source such as Android, Iphone etc. Using Spark, we capture real-time data through streaming API The streaming background with a 20-second window and streaming API is able to download 500 kb of data from which we search keywords such as Coronavirus, COVID-19, Pandemic, COVID19, covid19, covid-19, coronavirus, pandemic and extract  nearly 80 kb from that.
### Design Flow:
We originally built a account in the Twitter Developer API. Using the Spark Streaming program, we downloaded the tweets from provided API tokens & credentials. Our project have a sort of client & server model where we collected tweets through our application's Tweepy PY library that served as server level. Now we used the program Spark Streaming to submit the request and, the application will receive the server tweets on a window based model upon completion.

If customer receives tweets on window based setup, then two operations will be performed. First, we'd show feeling on fly for any tweet that streamed on the stream info. Second, after carrying out the series of transformations on the streaming tweets, we will be storing tweets into the HIVE system. Having saved the data in HIVE, by training on stored tweets we would be building a classification model. If model was trained then we'd run model on tweets in real time & predict the feeling.

The next level of the project is to compare scores on model and direct sentiment scores on tweets. This also describes the keyword reasons for categorizing a tweet into either positive or negative sentiment.

## Step by Step Implementation of the design:
### Data Extraction:
We had created twitter developer account for downloading twitter info, and have used tweepy python library & spark streaming background to download tweets. Every tweet is a raw json sample, which also had complex json format, we pre processed data & converted complex json to simple text format that can be managed and sent by socket to the client side system.
We transformed them from the client side into a table structure where we could write hive queries for some research. Results of the study are briefly clarified in the preliminary report.

### Server Client Implementation:
We adopted the client-serve approach to accessing the streaming twitter tweets. On the server, we used tweepy library to connect to the twitter streaming API with the appropriate credentials that we got from the twitter developer account. To pass data from server to client we used socket link. In browser, the data we received from streaming twitter.

The API is in the JSON format, which we have pre-processed on the server side, & sends simple text data to client side with appropriate fields. The tweepy will start to stream twitter data and put the data in socket.

On the client side we used the spark streaming context to collect the data from socket, configuring spark streaming context with a window of 20 units time and a sliding interval of 20 seconds which means that the next 20 windows of data will be read by the spark reader for every 20 seconds.


### Data Pre-processing:
If the client observes the data, we apply map and lower it to turn the data into table form and store it in a hive database. It's easier to write the Spark SQL queries from the hive, and to do some data analysis.

## Data Visualization:
* Most Widely used URL’s: The below figure shows the distinct URL’s present in the time frame
 
![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/Visualization_URL.PNG)

* Top 10 hashtags: The below figure shows the top 10 hashtags used in the particular timeframe
 
![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/Visualization_top10_hashtags.PNG)

* Positive vs Negative tweets: As the tweets we have collected are based on Covid-19 pandemic negative tweets are higher than positive tweets.
 
![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/Visualization_Positive_vs_negative.PNG)

* Tweets from different sources:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/Visualization_Sources.PNG) 

* Tweets from different locations: 

 ![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/Visualization_Location.PNG)

### Saving and loading the streamed data:
Using the Spark Streaming Background, we gather tweets for every 20 seconds and save them to the local folder with following options:- coalesce=1, which stores data in single file; headers are true, store file with headers. After we have collected the enough tweets to train the model, we merge all csv files through Globalize and load merged file to the Spark SQL sense, and create external hive tables. We've gathered about 50k tweets. We used TextBlob on the data for predicting feelings for each tweet and with the data we are training the ML model for predicting feelings about the meaning of sports. Below are the csv files that are saved.

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/Data_csv_files.PNG)

## Model Training:
To train the ML sentiment model we followed the below procedure
* Data Processing
* Initialization of model variables / Data division / Fit and Validation of mode
### Data Processing:
* Using the GLOB library we loaded all the files into one single DF.
* Because tweets are free text, we only tested the percentage of non-alpha tweets that was about 6.9%.
* We used a feature to clean up the tweets. As we feed the tweets into a model of ML. We need the needless words removed from the tweets. We have implemented the approach using regex.
* Used the Textblob model in -order to obtain the tweets' polarity scores and allocated a new column in the pandas dataframe
* Created 2 new columns to obtain the Sentiment score and definition that is described based on the polarity score. If < = 0 we tagged it to the negative feeling and scored it to 0, while if > 0 we tagged it to the positive feeling and scored it to 1
### Initialization of model variables / Data division / Fit and Validation of mode:
* We have divided the data into train and test splits using the test train split
* Initialized the TFIDF vector and performed the fit and transformed the train data in a single step.
* We have train features and test features separately in various TFIDF variables
* Logistic Regression, Decision Tree Classification, Random Forest Classification and Gradient initialized
* Generated a pipeline structure for each model for respective hyperparameters
* Now we fit the TFIDF train features for each classifier along with the positive and negative sentiment definition
* Next we predicted the test features of the ML models 
* All models observed the accuracy.
* Now we have downloaded the code TFIDF and ML(LR) using the jsonl
## Sentiment Comparison Model (User Defined Functions):
3 User Defined Functions have been created to serve the purpose
* Data Cleaning – Removing junk characters such as smileys, other language characters, etc. that that affect the output of the ML model being trained.
* TextBlob Prediction – This UDF will take the parameter of tweeting and call the TextBlob feature with the tweet, while the TextBlob will give the tweet a polarity of feel. We defined a threshold of 0 i.e. When polarity is less than 0, the feeling would be 'Negative' then 'Positive.'
* Model Prediction – We store the trained ML model in a folder using jsonlib after we have trained an ML model. In this UDF we load the model using jsonlib and predict feeling for a tweet and give the feeling back. 
### Stop Words:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/stop_words.PNG)

### Positive Words:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/positiv_words.PNG)

### Negative words:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/negative_words.PNG)

### Words with more importance:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/important_words.PNG)

### Words with less importance:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Increment%202/Project%201b%20Context%20Based%20Sentiment%20Analysis/Documentation/unnecessary_words.PNG)

## Finally our model is built and we have to make the predictions by using our already built model for the live streaming tweets.
Here we displayed the table in which first column contains user ID, second column contains the sentiment prediction of our custom build model and the final column contains the sentiment predicted by the user defined model.
Please find the code snippet below:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1b%20Context%20based%20Sentiment%20Analysis/Documentation/Sentiment_table_custom_predef.PNG)

Please find the output below:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1b%20Context%20based%20Sentiment%20Analysis/Documentation/sentiment_table.PNG)

### Accuracy comparison for Custom and Predefined model:
Please find the performance report of our custom model and Text Blob model.

### Accuracy for Custom Model:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1b%20Context%20based%20Sentiment%20Analysis/Documentation/Accuracy_Custom%20model.PNG)

### Accuracy for Textblob Model:

![](https://github.com/JAWolfe04/CS5590-Group-Project/blob/master/Final%20Project/1b%20Context%20based%20Sentiment%20Analysis/Documentation/Accuracy_textblob_model.PNG)

## Project Management:
### Lalith Chandra Attaluri(50%):
* Server Implementation
* Data Visualisation: Tweets from different sources, Tweets from different counties
* Data Pre processing & UDF’s creation
* Building the model
* Documentation
* Prediction comparision of the models on live tweets
### Pranitha Karumanchi(50%):
* Client Implementation
* Data Visualisation: Top 10 hash tags & Top 10 URL’s
* Training and Testing the model
* Word Cloud Implementation
* Accuracy comparision for Custom and pre defined models

## References:
* https://spark.apache.org/docs/latest/streaming-programming-guide.html
* https://towardsdatascience.com/almost-real-time-twitter-sentiment-analysis-with-tweep-vader-f88ed5b93b1c
* https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json
