Be sure that a dictionary is loaded (check in the preferences)

If a search



# Advanced search 

## Regular expression search 

[Regular expression](https://en.wikipedia.org/wiki/Regular_expression) can be use to search japanese expressions. 

For example **毎.** will return every results for the kanji **毎** followed by a single character. 

## Dictionary search with bushuu (kanji key) 

GjitenKai implement a new and uniq way to search for japanese expressions.

When searching for an expression with several kanji, which you partially reconize keys, you can replace a kanji with bracets containing bushuu. 

For example, given the word **代金**  : you know the second kanji (_kane_) but do not know the first one. 

With a regular expression search, you may search **。金** but this will output a huge amount of results. 

You can see that the first kanji has a **化** key. So you can put this key into bracet and search for **＜化＞金**
which will output only 10 results on the standard JMDict. 

Several kanji may be put into a bracet, and several bracets may be use. 