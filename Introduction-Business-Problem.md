In the final assignment of Coursera's Capstone IBM Project we are asked to define a problem or an idea of our choice, where we need to use Foursquare location data to solve or execute. Here I will explain my idea.

## The Problem

My friend Louis has just inherited a large amount of money and also a big empty venue situated in a neighborhood of the City of Lights, Paris. Louis's dream has always been to open his own business and he thinks this is an opportunity to make his dream come true. He wants to use inheritance money to transform his new venue into a lucrative business.

However Louis has one big question: What kind of business shall he open in order to maximize his chances of success? 

Knowing of my interest in the subject of Data Science, Louis has asked me to analyse available Data and give him a list of top 5 type of venues with highest probability of being successful. Deciding on what type of business should Louis open will depend on answering two questions:

1. In what type of neighborhood is Louis's venue situated? A neighborhood can be residential, commercial or touristic focused. While a residential area may need a high number of supermarkets, a commercial area instead needs places where workers can have a quick meal. So finding out in what type of neighborhood we are opening our business is crucial to our success. The first part of our task will be to cluster the neighborhoods of Paris to find out what type of neighborhood the venue is located.

1. Based on type of neighborhood we know what type of business thrives in those locations. However knowing that is not enough, it is important to know also how saturated the area is with those type of businesses. Yes residential areas need a lot of supermarkets, however there comes a point where there are too many supermarkets and opening a new one will not be successful. So the second question that we have to answer is from the list of types of places which ones exist in lesser quantity compared to other neighborhoods of same type.