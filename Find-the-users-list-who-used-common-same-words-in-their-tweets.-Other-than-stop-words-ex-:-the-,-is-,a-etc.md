Find the users who are using same word
Example:
    notify	Rob , David , Jacob
    friend      Sam, Peter, Kevin

**1.Create Users, Tweets, Stop words tables**

    create external table users(tweet_id String, user_name String, state String)
    row format delimited
    fields terminated by ','
    stored as textfile 
    location'/users/';

    create external table tweets(timestamp1 String, message String, tweet_id String)
    row format serde 'com.bizo.hive.serde.csv.CSVSerde'
    with serdeproperties(
    "separatorChar" = "\,",
    "quoteChar" = "\"")
    stored as textfile 
    location '/tweets/';
   
    create external table stop_words(stop_word String)
    stored as textfile 
    location '/stopwords';

**2. Use Hive context_ngrams() to find the word and its frequency.**

    create table word_cnt (struct_array ARRAY<STRUCT<ngram:array<string>, estfrequency:double>>);
    INSERT OVERWRITE TABLE word_cnt
    SELECT context_ngrams(sentences(lower(message)), array(null), 3171) as word_occurances FROM tweets;

**3. From above complex hive struct create simplified version of word to word_count table**

    create table non_stop_words (ngram string, estfrequency double);
    INSERT OVERWRITE TABLE non_stop_words 
    select X.ngram[0], X.estfrequency from (select explode(struct_array) as X from word_cnt) Z;

**4. From above table remove the stop words.**

    create table repeated_nonstop_words(word String, word_count int);
    insert OVERWRITE TABLE repeated_nonstop_words 
    select tw.ngram, tw.estfrequency from non_stop_words tw LEFT OUTER JOIN stop_words sw ON (tw.ngram = sw.stop_word)      WHERE sw.stop_word is NULL and tw.estfrequency>1 order by tw.estfrequency DESC;

**5. Against each non stop word with frequency>1, find all the users**

    select oq.word, collect_set(oq.user_id) un_set from (select word, iq.uid user_id from repeated_nonstop_words oq,  (select u.tweet_id uid, t.message tm from users u join tweets t on u.tweet_id=t.tweet_id) iq where  array_contains(split(iq.tm,' '), oq.word) order by word) oq group by oq.word having count(oq.word)>1;
