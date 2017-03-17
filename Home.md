# Hive query to find the number of users tweeted by state?

**Users:**

tweet_id,user_name,state

    Obey_Jony09,Riley Bell,MA
    Colten_stamkos,Lily King,RI
    Matty_T_03,Jackson Jenkins,GU
    savava143,Lauren Henderson,MA
    juliannpham,Noah Walker,PR
    Ful_of_Ambition,Levi Watson,OR

**Tweets:**

timestamp,message,tweet_id

    396124436476092416,"Think about the life you livin but don't think so hard it hurts Life is truly a gift, but at the  samit is a curse",Obey_Jony09
    396124436740317184,"“@BleacherReport: Halloween has given us this amazing Derrick Rose photo (via @amandakaschube, @ScottStrazzante) http://t.co/tM0wEugZR1” yes",Colten_stamkos
    396124436845178880,"When's 12.4k gonna roll around",Matty_T_03
    396124437168537600,"I really wish I didn't give up everything I did for you. I'm so mad at my self for even letting it get as far as it did.",savava143
    396124436958412800,"I really need to double check who I'm sending my snapchats to before sending it 😩😭",juliannpham

1.**Copy users, tweets files to hdfs**

    hdfs dfs -copyfromLocal /users.csv /users/users.csv
    hdfs dfs -copyfromLocal /tweets.csv /tweets/tweets.csv

**2.Create external hive tables**

    create external table users(tweet_id String, user_name String, state String)
    row format delimited
    fields terminated by ','
    stored as textfile 
    location 'users/';

**add serde jar to escape ',' in tweet column**

    add jar csv-serde-1.1.2-0.11.0-all.jar

    create external table tweets(timestamp1 String, message String, tweet_id String)
    row format serde 'com.bizo.hive.serde.csv.CSVSerde'
    with serdeproperties(
    "separatorChar" = "\,",
    "quoteChar" = "\"")
    stored as textfile 
    location '/tweets';

**3.Query to find the number of users tweeted by state.**

    select u.state, count(u.user_name) from users u join tweets t on u.tweet_id = t.tweet_id group by u.state;





