Users:

    Obey_Jony09,Riley Bell,MA
    Colten_stamkos,Lily King,RI
    Matty_T_03,Jackson Jenkins,GU
    savava143,Lauren Henderson,MA
    juliannpham,Noah Walker,PR
    Ful_of_Ambition,Levi Watson,OR

Tweets:

    396124436476092416,"Think about the life you livin but don't think so hard it hurts Life is truly a gift, but at the  samit is a curse",Obey_Jony09
    396124436740317184,"“@BleacherReport: Halloween has given us this amazing Derrick Rose photo (via @amandakaschube, @ScottStrazzante) http://t.co/tM0wEugZR1” yes",Colten_stamkos
    396124436845178880,"When's 12.4k gonna roll around",Matty_T_03
    396124437168537600,"I really wish I didn't give up everything I did for you. I'm so mad at my self for even letting it get as far as it did.",savava143
    396124436958412800,"I really need to double check who I'm sending my snapchats to before sending it 😩😭",juliannpham

1.**Copy users, tweets files to hdfs**

**   hdfs dfs -copyfromLocal /users.csv /users/users.csv**
   **hdfs dfs -copyfromLocal /tweets.csv /tweets/tweets.csv**

****2.Create external hive tables****

   **create external table users(tweet_id String, user_name String, state String)**
   **row format delimited**
   fields terminated by ','
   stored as textfile 
   location 'users/';

**3.add serde jar to escape ',' in tweet column and create tweets table**

   add jar csv-serde-1.1.2-0.11.0-all.jar

   create external table tweets(timestamp String, message String, tweet_id String)
   row format serde 'com.bizo.hive.serde.csv.CSVSerde'
   with serdeproperties(
   "separatorChar" = "\,",
   "quoteChar" = "\"")
   stored as textfile 
   location '/tweets';

**4.Write UDF to find whether tweet has repeated word(not stop word) or not**


	import java.util.ArrayList;
	import java.util.HashMap;
	import java.util.List;
	import java.util.Map;
	import java.util.regex.PatternSyntaxException;

	import org.apache.hadoop.hive.ql.exec.UDF;
	import org.apache.hadoop.io.Text;

	public class NonRepeatedWords extends UDF {

		Text t = new Text();
		List<String> stopWords = new ArrayList<String>() {
		private static final long serialVersionUID = 1L;
		{
			//Load list of stop words
			         add("a");add("able");add("about");add("across");add("after");add("all");add("almost");add("also");add("am");add("among");add("an");add("and");add("any");
			add("are");add("as");add("at");add("be");add("because");add("been");add("but");add("by");add("can");add("cannot");add("could");add("dear");add("did");
			add("do");add("does");add("either");add("else");add("ever");add("every");add("for");add("from");add("get");add("got");add("had");add("has");add("have");
			add("he");add("her");add("hers");add("him");add("his");add("how");add("however");add("i");add("if");add("in");add("into");add("is");add("it");add("its");
			add("just");add("least");add("let");add("like");add("likely");add("may");add("me");add("might");add("most");add("must");add("my");add("neither");add("no");
			add("nor");add("not");add("of");add("off");add("often");add("on");add("only");add("or");add("other");add("our");add("own");add("rather");add("said");
			add("say");add("says");add("she");add("should");add("since");add("so");add("some");add("than");add("that");add("the");add("their");add("them");add("then");
			add("there");add("these");add("they");add("this");add("tis");add("to");add("too");add("twas");add("us");add("wants");add("was");add("we");add("were");
			add("what");add("when");add("where");add("which");add("while");add("who");add("whom");add("why");add("will");add("with");add("would");add("yet");
			add("you");add("your");
		}};

		public Text evaluate(Text i){
			try {
				Map<String, Integer> occurrencesMap = new HashMap<String, Integer>();
				String[] splitArray = i.toString().split("\\s+");
				for(String word:splitArray){
					// because all my stop words are in lowercase
					word = word.toLowerCase().trim();
					// check if this word is a stop word
					if(stopWords.contains(word)) {
						continue;
					}
					
					Integer oldCount = occurrencesMap.get(word);
					if ( oldCount == null ) {
						//If this is first put word, 1
						occurrencesMap.put(word, 1);
					} else {
						//If a word already there then first get the count of old word and           increment.
						occurrencesMap.put(word, occurrencesMap.get(word) + 1);
						t.set("1");//Since wordCount>1 return 1(true)
						return t;
					}
				}
			} catch (PatternSyntaxException ex) {
			}
			t.set("0");//Non repeated word so returns 0
			return t;
		}
	}

**5.Generate Jar and add it to Hive using below command**

   add jar nonRepeatedwords.jar

**6.Create temporary function**

   create temporary function record_level_ngrams as 'com.hive.ngrams.NonRepeatedWords';

**7.Final Query to retrive users who have used non repeated words in their tweets.**

   select u.user_name from users u left join  tweets t on u.tweet_id = t.tweet_id where record_level_ngrams(t.message)!=0;
  