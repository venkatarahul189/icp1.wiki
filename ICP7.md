### Video Link:-https://youtu.be/P3Sng2cg9Fg
### Question-1
*  Here first i imported the MultinomialNB and after that i given the command of twenty train.
* Here the multinomialnb is used to word count for the text classifications and then i make the vectorizer to use bigarm.
*  Then i use predicted1 = clf1.predict(X_test_tfidf1) to find the accuracy of multinomialnb.
*  And finally i use acc_knn = round(svc.score(X_train_tfidf, twenty_train.target) * 100, 2) to find the SVC accuracy.

### Question-2 Extract the following web URL text using BeautifulSoupand save the result in a file “input.txt”. Apply the following on the “input.txt” file https://en.wikipedia.org/wiki/Google
* Here first i take the url text using beautiful soap.
* Here i used soup = BeautifulSoup(source_code, "html.parser") to import the data.
* And then i take body = soup.find('div', {'class': 'mw-parser-output'})
    file.write(str(body.text)) for the parsar output.
*  And after that i used the stokens = nltk.sent_tokenize(sentence) for the use of sentence tokenization and wtokens = nltk.word_tokenize(sentence) for 
   the word tokenization.
*  And after that i apply stemming pStemmer = PorterStemmer()
                                   lStemmer = LancasterStemmer()
                                   sStemmer = SnowballStemmer('english')
*  And then i apply POS lemmatizer = WordNetLemmatizer() to built in function to returns the input.
*  Finally i print all the named entity recognition to print(ne_chunk(pos_tag(word_tokenize(s)))).
 
### Learnings:- 
     * In this lesson i learned about the tokenization and how to apply the named entity.
     * And i learned about the trigram and lemmatization.

### Challenges:
     *  Every thing looks good.





