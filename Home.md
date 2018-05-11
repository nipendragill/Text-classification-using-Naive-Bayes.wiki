Welcome to the Text-classification-using-Naive-Bayes wiki!

I have trained the data_model on 20_newspaper_group dataset available on internet
The dataset contains 19997 files
I have taken 17000 for training  and rest for testing

**Libraries used**
1. pandas
2. numpy
3. sklearn.metrics
4. nltk.corpus to import stopwords
5. FreqDist from nltk
6. random 
7. from nltk.tokenize imported word_tokenize, sent_tokenize

    **Methodology used**

Data_set contains 20 different classes
A dictionary is created containing these 20 classes
Each dictionary key also contains a dictionary contaning word as key and count of word in given class as key
A complete_word dictionary is created using all the data_train words
From this dictionary i have picked top 5000 words using FreqDist library

       **Output methodolody**
output is printed using confusion_matrix 
classification_report is also printed 

      **Accuracy**
82% accuracy is obtained.

      **classification_matrix**

[[119   0   1   0   1   0   1   1   2   2   1   1   0   3   0   1   1   2 1  14]
 [  0 105   5   4   6   3   2   0   1   2   1   0   5   3   2   0   0   0 0   0]
 [  2   4 109  13   2   4   3   2   0   0   0   0   3   0   0   0   0   0 0   0]
 [  0   0   3 121   6   4   4   6   1   1   0   0   4   0   0   0   0   0 0   0]
 [  0   2   2   8 132   1   3   0   0   0   1   1   2   0   1   0   0   0 0   0]
 [  0  13   5   3   3 131   1   0   0   0   0   1   1   1   0   0   0   0 0   0]
 [  0   0   1   2   0   1 122   3   4   1   1   0   5   1   1   0   0   0 1   0]
 [  0   0   0   1   5   1   4 132   6   0   0   0   3   0   0   0   2   0 0   0]
 [  0   0   0   0   2   0   2   3 147   1   0   0   0   0   0   0   0   0 0   0]
 [  1   1   0   0   1   0   1   2   1 136   3   0   2   0   1   0   0   0 0   0]
 [  0   0   0   1   0   0   1   2   1   4 139   0   0   0   0   2   0   0 1   0]
 [  0   3   1   2   1   1   0   1   2   0   0 125   3   0   0   0   2   1 4   0]
 [  0   3   2   4   4   0   3   5   1   0   0   2 108   0   1   0   0   0 1   0]
 [  5   3   2   0   0   0   6   2   5   0   1   0   2 126   3   0   0   1 0   0]
 [  2   2   1   0   2   0   1   0   3   1   0   0   4   2 144   0   0   0 1   0]
 [  0   1   0   0   0   0   0   1   0   1   0   0   0   0   0 145   0   1 1   0]
 [  0   0   1   1   1   0   2   1   4   1   0   3   3   0   0   0 138   0 2   3]
 [  6   1   0   2   1   0   2   3   3   1   1   0   0   1   0   0   1 121  5   1]
 [  1   0   0   0   0   0   1   2   1   1   2   0   0   2   2   0  16  10 96  16]
 [ 35   0   2   0   0   0   1   4   1   0   0   0   3   0   1   8  11   0 15  62]]


    **classification Matrix**

       precision    recall  f1-score   support

             alt.atheism       0.70      0.79      0.74       151
           comp.graphics       0.76      0.76      0.76       139
 comp.os.ms-windows.misc       0.81      0.77      0.79       142
comp.sys.ibm.pc.hardware       0.75      0.81      0.78       150
   comp.sys.mac.hardware       0.79      0.86      0.83       153
          comp.windows.x       0.90      0.82      0.86       159
            misc.forsale       0.76      0.85      0.81       143
               rec.autos       0.78      0.86      0.81       154
         rec.motorcycles       0.80      0.95      0.87       155
      rec.sport.baseball       0.89      0.91      0.90       149
        rec.sport.hockey       0.93      0.92      0.92       151
               sci.crypt       0.94      0.86      0.90       146
         sci.electronics       0.73      0.81      0.77       134
                 sci.med       0.91      0.81      0.85       156
               sci.space       0.92      0.88      0.90       163
  soc.religion.christian       0.93      0.97      0.95       150
      talk.politics.guns       0.81      0.86      0.83       160
   talk.politics.mideast       0.89      0.81      0.85       149
      talk.politics.misc       0.75      0.64      0.69       150
      talk.religion.misc       0.65      0.43      0.52       143

             avg / total       0.82      0.82      0.82      2997
