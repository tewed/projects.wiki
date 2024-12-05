# A Framework for Approaching a Machine Learning problem

I have been in Data Science for a few years now (11 to be exact - at that time it was called Data Mining), and researching and applying various steps involved in building machine learning models.   

I have been involved in coaching and teaching newer entrants to the field over the years, especially around the practicalities of applying what they know in a business setting.  I am astounded to see how little practical application is being taught in leading universities and online courses.  More often than not, mention is made that “it is not as easy as this”, with no steps to help resolve this or guide you through it.  Considering the importance behind knowing how to go about applying your skills in the real world, I am amazed to this day about the lack of content on this subject, compared to content on the actual technical building of a model.  

I have thus decided to write this series on how to approach a problem when presented, and to get to a stage where you can actually start building that shiny new model.  You do not receive a “Kaggle–like" clean dataset, with a clearly defined problem and a very specific success criteria  (which is usually only linked to a performance metric chosen for some or other reason) when you are in a large organization.  You need to do some of your own legwork to get to that stage.  

The framework presented is based on my experience working for large financial institutions, to help new Data Scientists bridge the gap between theory and practice when walking into a new position, into a new field or into the working world. Although I will touch on some technical points in this, the aim is not to go through steps of coding and building a machine learning model - that is something you can find easily through a quick Google search.  The goal is to help guide the thinking of Data Scientists to solve a real world problem they might face in the workplace.
  
The framework is by no means exhaustive, or reflective of every organization out there, but should serve as a starting point when approaching a problem at hand and guide your thinking when attempting to solve a problem presented by business stakeholders.  

Since my experience primarily involves financial institutions, I have decided to work with the specific example provided below, as I believe it is a general concern for most organizations. This example will be used to provide some concrete examples of how to approach a particular portion of the problem you are presented with.


Let's consider the below scenario:  
***
      One of your clients has approached you to assist in preventing client churn.
***



## 1.  Understand and  interrogate the problem you are approaching:  
Start interrogating the problem you were presented with by getting more specific.  Ask as much information around the problem as you need to, to ensure you have a _full_ understanding of what is going on and potentially what the impact will be in future.

### Some questions to prompt both your, and your stakeholder's thinking:  

> What is the problem?  Is it a problem at all?  
> How did the stakeholder come to identify this problem?  
> Is this a new problem?  
> Why is this a problem?  
> Where is the problem, specifically?  
> Why do they want you to approach this problem?  

These questions might all seem a bit philosophical and useless to ask (they did approach you with a _problem_ after all), but they are very important to ask at the right time.  Some of the questions you might not be able to get an answer to and it would need further investigation – that is fine.  It will also force the stakeholder to think about what is going on, or it will show you that they have put some thought into it before approaching you, rather than coming in a panic because their boss told them to do something.  

Understanding why it is a problem or whether it is a problem, could help you define your predictor variable or target group, or even nullify the project in its entirety.  

There might be some instances where they see a specific metric on a dashboard, but upon investigation, it might mean that the dashboard has some inaccuracies, or some other anomalous behavior is influencing the figures they see.  

***
      Bulk closures of dormant accounts might have caused a sudden spike in the attrition rate.  
          This is not to say that accounts closing is _not_ an issue, however.  

      It could also be that a new measure was developed and not sufficiently tested and sense checked, 
          which could then be that a metric was miscalculated.
***


> Why is a machine learning model the answer to this problem? Why not a simpler solution? What has previously been tried?  

This could prove valuable to define a benchmark for future use in your model.  

> What would be classified as success in this project (note, that this is _not_ necessarily the same as a good model/solution)? Is it revenue, client retention targets being improved or anything else? Why is this classified as success?  

The success measures are what is important to your client, and should be to you too.  This is where the _value_ of having a model will be shown and proved.  A good AUC can only take you so far in convincing a lay-person of why a model is needed or better, and often only having that is not good enough.

> What does the execution of the model look like? 
> Does someone have to take the model outputs and do something with it?  

This could influence how you go about defining your features and the types of models you use.  

> Will the model be used to make certain decisions? What are these decisions? Why these decisions?  
> Is the business comfortable leaving the decision to the model? At which point will they be?  
> Do you need to interpret the results you are showing, or why the model provides a certain result?  

It might be that the decisions will still default to a person at first, and you would need to build trust in the model by running in parallel with the human’s decisions. Explaining why the model made certain decisions vs what the human decision was would be important in that instance. You might then need to tailor your model to align more to how the domain expert makes the decision vs doing it on its own. You might also need to show metrics that your model actually performed better when running in parallel and making decisions.

### Technical Questions  

These questions are around some the practical considerations _you_ (as the data scientist) would need to take into account around the model, should the project go further after engaging with the stakeholder.  I might go into detail on the below at a later point, but right now I believe there is enough written about it out there, to consider depending on your unique scenario.

> What are some technical requirements around deployment of the model?  

Infrastructure, environment, software versioning etc  

> To your knowledge, do you have the correct data available in an automated manner? Can you get the data you need?  

You might need to speak to other people in the team on where to find data that will fit your use case, or to align to the problem at hand.  

> Do you have a place to run this model with _no_ human intervention, unless something breaks – also called a Production environment?  

This is one of the most important aspects you need to consider.  Manually scoring a model every month might not seem like a big deal, but if you have 10..15..20..25.. things that _need_ to run every month/week/day/hour - your time can get consumed by operational processes very quickly and easily.   Rather than you adding incremental value, you are then relinquished to maintain- and ensure all the projects finish processing on time.

At this point you should also be able to start thinking and asking questions around the _ethics_ of the problem you are solving.  Some considerations are mentioned in the section.


***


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
VALIDATING/VETTING the Model

References:
https://searchenterpriseai.techtarget.com/feature/How-to-build-a-machine-learning-model-in-7-steps
