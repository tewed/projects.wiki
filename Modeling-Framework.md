# A Framework for Approaching a Machine Learning problem

I have been in Data Science for a few years now (11 to be exact, and at that time it was called Data Mining), and researching and applying various steps involved in building machine learning model.   

Through all my years I have been involved in coaching and teaching newer entrants to the field, especially around the practicalities of applying what they know in a business setting and I have been astounded to see how little practical application is being taught in leading universities, and online courses.  More often than not, mention is made that “it is not as easy as this”, with no steps to help resolve this.  Considering the importance behind this, I am still amazed to this day about the lack of content on this subject, compared to the actual building of a model.  

I have thus decided to write this series on how to approach a problem when presented, and to get to a stage where you can actually start building that shiny new model.  You do not receive a “Kaggle–like" clean dataset, with a clearly defined problem and a very specific success criteria  (which is usually only linked to a performance metric chosen for some or other reason).  

The framework presented is based on my experience working for large financial institutions, to help new Data Scientists bridge the gap between theory and practice when walking into a new position. Although I will touch on some technical points in this series, the aim is not to go through steps of building a machine learning model - that is something you can find easily through a quick Google search.  
  
The framework is by no means exhaustive but should serve as a starting point when approaching a problem at hand and help guide thinking when attempting to solve a problem presented by business.
Since my experience primarily involves financial institutions, I have decided to work with the specific example provided below, as I believe it is a general concern for most organisations. This example will be used to provide some concrete examples of how to approach a particular portion of the problem you were presented with.

***
      One of your clients has approached you to assist in preventing client attrition
***



## 1.  Understand and  interrogate the problem you are approaching:  
The first step is to start looking at the problem in a more specific manner and asking the stakeholder as much as possible information that can help you understand the problem at hand better.

Why do they want you to approach this problem?  Why is it a problem?  Is it a problem?  
  
These might seem a bit philosophical (I mean, they approached you with a PROBLEM after all, why ask if it is a problem), but it is very important to ask at the right time, although the last question might require some investigation.  Understanding why it is a problem, or whether it is a real problem could help you in identifying your target group/variable.  
  
There might be some instances where they see a problem on some dashboard, but upon investigation, it might mean that the dashboard has some inaccuracies, or some other behaviour is influencing the figures they see.
  
  
  
 Are you trying to predict an event happening at some point in time? (a classification problem)  
       Are you trying to Quantify the event as well?
   Are you trying to predict how much of something is going to happen?  (A regression problem)
   Why are you trying to perform this prediction?  What benefit will it hold?  
   _At this point you should be able to start asking questions around the ETHICS of the problem you are solving - see point 2_  
   Why is a machine learning model the answer to this problem?  Why not a simpler solution?  What has previously been tried?  
   What is classified as success in this project (note, that this is NOT necessarily the same as a good model)?  Is it revenue, client acquisition targets etc.  Why is this classified as success?  
   What does the execution of the model look like?  Does someone have to take the model outputs and do something with it?  Will it be used to make certain decisions?  What are these decisions?  Why these decisions?  Is the business comfortable leaving the decision to the model?  At which point will they be?
   Do you need to interpret the results you are showing, or why the model provides a certain result?  For example: in credit, you might need to provide people with a reason they were declined for a Credit application

   What are some technical requirements around deployment of the model?  Do you have the data available in an automated manner?  Do you have a place to run this model with NO human intervention, unless something breaks

## 2. Ethical considerations (beforehand):  

Ethics are an important part of any machine learning problem, and care must be taken not to apply questionable ethical practices while working on, and solving a machine learning problem.  
Some questions for consideration:  
How was the data collected?  
Are there concerns around how the data was collected wrt biases in the collection process?  Was it focused on a certain demographic, or excluding a particular demographic?  
Do you have consent from the "data subjects" to analyse the data?  

Is the data personally identifiable?  Is this an issue?  It might not always be an issue - if, for example, you need to use names to link to telephone numbers as part of trying to match people to phone numbers to contact them in case of an emergency, it is crucial to have it identifiable.  However, in trying to predict client attrition - not really needed.  In some instances, you also need it to be identifiable, to verify source data with the data you are analysing, however this should ideally need to only be in the minority of cases.  

Are there any data points that can implicitly drive a bias in the data, although it doesnt directly reflect a bias?  Are these values strictly necessary?  An example of this will be are in which someone lives - due to various circumstances, it might be that certain population groups are concentrated in certain areas, and this might cause an implicit bias in the data.  

How will you check for bias in the model results after the model has been implemented?  Do you have a particular measure, algorithm planned to use?    What would make sense?  If profiling - on which factors are you aiming to profile?  Are you applying the "Disparate impact" test?



## 3.  Define the target variable:  
  A robust definition of the target variable needs to be compiled, to ensure that the problem you are trying to solve, is captured sufficiently.  This can greatly depend on the exact problem you are trying to solve, so I add an example below with questions to think of:

Are you trying to predict an event happening at some point in time? 
Closures in a specific month, on a specific date (a classification problem)
Are you trying to Quantify the event as well? Are you trying to predict how much of something is going to happen? (A regression problem) Why are you trying to perform this prediction? What benefit will it hold?
Are you trying to predict an event happening at some point in time? 
Closures in a specific month, on a specific date (a classification problem)
Are you trying to Quantify the event as well? Are you trying to predict how much of something is going to happen? (A regression problem) Why are you trying to perform this prediction? What benefit will it hold?


***
###  Example:   
   Has a client left when they physically delete/close their account?  
   Or when they stop using your product and become dormant (for example, 30 days)? How long of a dormancy period is sufficient?  
   For how long would they need to have stopped the service before considering that they left? (this might involve some analysis beforehand) 
   Are they considered as having left at the START of the dormancy period (when they start becoming dormant), or only after they were dormant for   30 days (as per the example)?  
   Are there different reasons available for leaving?  Are they all relevant?  Are some of them?  Are they logged appropriately - maybe some of them are logged as it is the first reason on a dropdown list?
   How long do you have to stage an intervention?  You want to know early enough beforehand to intervene and prevent the client leaving- this will influence how you structure the data you use to model and predict
***

   


## 4. Investigate and decide the type of model that will be required:
Various classification and regression models exist; thus, you need to decide on which ones you are interested in and will be worthwhile investigating.  
Do you need the model to be interpreted by a person? How knowledgeable and trusting are they of machine learning? These 2 questions might point you towards logistic regression, however methods exist that will help interpret more “black-box” models like a random forest (LIME for example).  Here, however, you also need to decide whether or not the extra complexity is ACTUALLY worth it – you might get better accuracy - but is it worth the extra time to build, interpret and score?

What are the baseline measures you are trying to beat?  By how much are you trying to beat it?  Why is this the baseline measure?
How are you evaluating how well the model performs, technically? Why these measures and not others?  
What are acceptable criteria for the model and this measure? What is the baseline value you are trying to beat?  

***
You might want to just decrease the current attrition rate, and any improvement on that rate will be the target.
However - you want to decrease the rate you DEFINE as part of the target variable. You might have been approached due to account closures rising, however, during your analysis you realise clients are also becoming dormant and not always closing their accounts. This new rate is the baseline you will compete with, not the initial problem raised
***




SCORING FREQUENCY  
PREDICTION FREQUENCY  
PREDICTION TIME PERIOD (AHEAD OF TIME)  
LIVE BEHAVIOUR?  
DATA EXTRACTION AND RULES FOR THE DATA  
PRESENTING THE MODEL


References:
https://searchenterpriseai.techtarget.com/feature/How-to-build-a-machine-learning-model-in-7-steps
