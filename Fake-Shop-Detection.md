# Further information on the topic of fake-shop detection

L. Beltzung, A. Lindley, O. Dinica, N. Hermann, R. Lindner: "**Real-Time Detection of Fake-Shops through Machine Learning**" in: 2020 IEEE International Conference on Big Data - The 4th International Workshop on Big Data Analytic for Cybercrime Investigation and Prevention [[Researchgate Pre-Print](https://www.researchgate.net/publication/346317401_Real-Time_Detection_of_Fake-Shops_through_Machine_Learning)]

[Gamification and Fake-Shop Detection](https://netidee.at/detect/echtzeitschutz-vor-fake-shops-durch-machine-learning)

[Deployed Version of the Fake-Shop Detection Software free to use at http://www.fakeshop.at](http://www.fakeshop.at)

# Machine Learning Models and Fake-Shop Dataset
Please note that the repository does not contain any pre-trained machine learning models nor datasets. The MAL2 project however has collected and currated and annotated an archived html corpus dataset of fake-shops, the largest of its kind, free to use For research and scientific purposes. [Click here to request access to the corpus dataset](https://malzwei.at/anfrage/copy_of_anfrage).

## What does the fake shop dataset of MAL2 include?
Customers report suspected cases of fraudulent online shops to the Watchlist Internet. ÖIAT's experts check these reports in a manual and multistage procedure. The suspicions of customers were confirmed in 96% of cases (2.814) during the MAL2 project. The evaluation of the tool-supported evaluation procedure shows that 85% of the fake shops and 83% of the trademark counterfeit shops could be clearly identified as such after stage one of the procedure ("online research"). In stage two "payment methods" a further 13% and 16% followed respectivley. In stage three "review of imprint information", 1.8% and 0.3% followed. 

The results of the expert-supported fake shop evaluation procedure are part of the fake shop data set. 2.756 fake shops and 283 professional online shops were archived for the machine learning application of the MAL2 project. Professional shops include providers that have been awarded the Austrian e-commerce quality mark.

The dataset archival is based on the open source web crawling framework Scrapy and is written in Python. The main function of the tool is to archive relevant contents of websites that could be relevant for the classification of fake shops. This includes all HTML code, CSS code, images of a url and all first order links.

The Scrapy object LinkExtractor is used to define which characteristics are archived. In addition, a screenshot of the page is created using a docker container with the Javascript rendering service Splash. A log file with timestamp, software version and category of the webshop is saved with the archive record.
