Welcome to the KDM_ICP6 wiki!


## a. Description about the ICP

This ICP is about to analyze the amazon reviews CSV file using the LDA model. Also, we have to pick 3 hyperparameters and change their values to see the coherence score and visualize it.


## b. Objective 

The object of this project is to help us to analyze text and to classify text in a document to a particular topic. 

## c. Design/ implementation (include screenshots with explanations)

Each bubble on the left-side circle plot exemplifies a topic. The larger bubble, the more prevalent is that topic. On the other hand, the right-sidebar chart represents the overall term frequency (Blue) and the estimated term frequency within the selected topic(Red).

SC#1: 
![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/1.png?raw=true)

In the above screenshot, I used the "chunksize" parameter which is used to see how many times the number of documents is used in each training chunk. So, I can figure out that there are overlaps in 6 and 7 and it's too small and more similar. On another side, as much as the bubble is far away from another one like  2 and 4 that means they have different topics and they did not have any similar words.


SC#2: 
![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/2.png?raw=true)

In this screenshot, I changed the alpha value from 'auto' to 'symmetric' and decrease .20 in the eta.  I noticed that all the topics are overlapped except the 1 & 4 bubbles.



SC#3: 
![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/3.png?raw=true)

Here, I replaced "alpha" with "per_word_topics" hyperparameter. "per_word_topics"  is to sort a list of topics in subsiding order of most likely topics for that word. Also, I decrease the "passes" value to 5 and increase "chunksize" value to 5000. The result is I got more bubbles with different sizes. (20 bubbles)


![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/LDA%20model%20and%20Coherence%20score%20table.png?raw=true)

This table shows that the hyperparameters that I used and the coherence scores. As shown in the screenshot, the coherence score that we got is too similar to in each hyperparameter and I wouldn't notice the difference. Therefore, I can't decide which one has the best value.

## d. Video link

[https://drive.google.com/file/d/1IjLyolXG36YAz49hvw1I4hCvFM7AxmUf/view?usp=sharing](https://drive.google.com/file/d/1IjLyolXG36YAz49hvw1I4hCvFM7AxmUf/view?usp=sharing)

## e. Conclusion

_**i. What you have learned from the ICP?**_
I learned how the Latent Dirichlet allocation (LDA) works, how to visualize the data using pyLDAvis library. 


_**ii. What challenges you have faced?**_
The only challenge that I've faced in this project is to understand how the hyperparameters work and what each hyperparameter does.

REF: https://radimrehurek.com/gensim/models/ldamodel.html