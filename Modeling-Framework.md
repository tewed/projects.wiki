# A Framework for building a Supervised Machine Learning Model
This serves to be a framework that can be followed when approaching a potential Supervised Machine Learning problem


## 1.  Understand and  interrogate the Problem you are trying to solve:  
   Are you trying to predict an event happening at some point in time? (a classification problem)  
       Are you trying to Quantify the event as well?
   Are you trying to predict how much of something is going to happen?  (A regression problem)
   Why are you trying to perform this prediction?  What benefit will it hold?  
   _At this point you should be able to start asking questions around the ETHICS of the problem you are solving - see later_  
   Why is a machine learning model the answer to this problem?  Why not a simpler solution?  What has previously been tried?  
   What is classified as success in this project (note, that this is NOT necessarily the same as a good model)?  Is it revenue, client acquisition targets etc.  Why is this classified as success?  
   What does the execution of the model look like?  Does someone have to take the model outputs and do something with it?  Will it be used to make certain decisions?  What are these decisions?  Why these decisions?  Is the business comfortable leaving the decision to the model?  At which point will they be?
   Do you need to interpret the results you are showing, or why the model provides a certain result?  For example: in credit, you might need to provide people with a reason they were declined for a Credit application

   What are some technical requirements around deployment of the model?  Do you have the data available in an automated manner?  Do you have a place to run this model with NO human intervention, unless something breaks


## 2.  Define the target variable:  
  A robust definition of the target variable needs to be compiled, to ensure that the problem you are trying to solve, is captured sufficiently.  This can greatly depend on the exact problem you are trying to solve, so I add an example below with questions to think of

***
###  Example: Predicting client attrition   
   Has a client left when they physically delete/close their account?  
   Or when they stop using your product and become dormant (for example, 30 days)? How long of a dormancy period is sufficient?  
   For how long would they need to have stopped the service before considering that they left? (this might involve some analysis beforehand) 
   Are they considered as having left at the START of the dormancy period (when they start becoming dormant), or only after they were dormant for   30 days (as per the example)?  
   Are there different reasons available for leaving?  Are they all relevant?  Are some of them?  Are they logged appropriately - maybe some of them are logged as it is the first reason on a dropdown list?
***

   


## 3.  Investigate and decide the type of model that will be required:  
  Various classification and regression models exist, thus you need to decide on which ones you are interested in, and will be worthwhile investigating.
  You might want to predict that a client will leave (classification), but you also need the model to be interpreted by a human user, either with knowledge of machine learning, or a lay person - this might point you towards logistic regression, however methods exist that will help interpret more complex models like random forests   

  What are the baseline measures you are trying to beat?  
  How are you evaluating the how well the model performs? Why these and not others?  
  What are acceptable criteria for the model and this measure? What is the baseline value you are trying to beat?    
  
  

References:
https://searchenterpriseai.techtarget.com/feature/How-to-build-a-machine-learning-model-in-7-steps
