You both need to write about the processes we went through to get the completed product.  Shiv talk about the front end and Jonathan discuss all the processes you did to get the back end working. 
Process: how did you tackle this problem? Use images and extended captions to explain
the design process and how your ideas evolved. Mention any limitations or relevant theory.


***

**Shiva**

Based upon the concept we assessed the form factor of the table. Initially, the table was to take a square form, however, due to technical constraints, our decision was to take the rectangular form and this hosted up to six users simultaneously. We conducted ethnographic studies to observe coffee shops to understand how people interact with each other as our primary research. As part of our secondary research, we looked at existing touch tables and its available interactions. Based on our research and given the context of use, we decided to feed off existing interactions that are familiar to users. 

Building on that, we decided to have a touch and drag interaction to explore the earth interface to expand the explorative nature of earth and also in terms of the news interface, we came up with interactions such as rotate, scale and moving of cards. Imbibing these interactions made us consider 3 user interfaces for which we bodystormed and tested each instance. 


***

**_The following are the three instances of UI that we had explored and bodystormed (put images here)_**

***

From the three user interfaces we looked at, the first entailed a split view of twitter feeds versus news articles on the other side this was as per the initial concept. The issue with this UI was that this hampered users on polar opposites of the interface to access either news or twitter but not both together. 

The second interface showcased six pockets across the table. This UI was cultivated to allow users easy access to both tweets and news articles at their seat. 
The three user interfaces we decided to have a split screen where we would have news articles from one side and tweets on the other. 




**Jonathan** 

There were three elements to processing this prototype:

1. Touch interaction
1. Unity back-end (C# that handles the result of the interaction)
1. PHP on the server that handles requests

How it started off was attacking the touch interaction problem, as we required multiple interactions at the same time without them breaking each other. 

At first, I looked into writing all these gestures myself, this took unacceptably long.


So I managed to find a code base for unity called TouchScript (https://github.com/TouchScript/TouchScript/wiki) this allowed all gestures to be fully functional without arduous coding sessions, although the way to setup this code base in different environments is not well documented. 


Next came the C# back-end within unity, this was simple but the multi-touch functionality would break at random points during testing phases. This area was just a learning experience with Unity's methods. 


Finally to the PHP, this needed a zone to be set up dailyplanet.uqcloud.net with public access on the front end. This part was solely for gathering Twitter data as the API I used for News (NewsAPI.org) was handled within our Unity's back-end.


As an example request to our back end, it needs a Geocode (world position) and a search term, so "dailyplanet.uqcloud.net/search.php?term=hello&geocode=-21.654321,77.654321,200mi" is a valid request that would print the results for me to grab using a WWW method within Unity. 