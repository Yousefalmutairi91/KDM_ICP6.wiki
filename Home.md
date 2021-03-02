Welcome to the KDM_ICP6 wiki!


## a. Description about the ICP

This ICP is about to analyze the amazon reviews CSV file using the LDA model. Also, we have to pick 3 hyperparameters and change their values to see the coherence score and visualize it.


## b. Objective 

The object of this project is to help us to analyze text and to classify text in a document to a particular topic. 

## c. Design/ implementation (include screenshots with explanations)

I have changed 3 hyperparameters in the code and each time I change and remove some hyperparameters. 

SC#1: 
![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/1.png?raw=true)

In the above screenshot, I used the "chunksize" parameter which is used to see how many times the number of documents is used in each training chunk.

(corpus, num_topics = 10, id2word=dictionary, passes=30, alpha='auto', eta=0.90, chunksize=2000)


SC#2: 
![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/3.png?raw=true)




SC#3: 
![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/3.png?raw=true)


In addition, the table below shows the hyperparameters that I used and the coherence scores. As shown in the screenshot, the coherence score that we got is too similar to in each hyperparameter and I wouldn't notice the difference. Therefore, I can't decide which one has the best value.

![](https://github.com/Yousefalmutairi91/KDM_ICP6/blob/main/screenshots/LDA%20model%20and%20Coherence%20score%20table.png?raw=true)


## d. Video link

[Video link](https://drive.google.com/file/d/1IYlyOGRzC5_KXbAuK7hGpPwse3cf7fL6/view?usp=sharing)


## e. Conclusion

_**i. What you have learned from the ICP?**_
I learned how the Latent Dirichlet allocation (LDA) works, how to visualize the data using pyLDAvis library. 


_**ii. What challenges you have faced?**_
The only challenge that I've faced in this project is to understand how the hyperparameters work and what each hyperparameter does.

REF: https://radimrehurek.com/gensim/models/ldamodel.html