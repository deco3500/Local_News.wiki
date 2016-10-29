You both need to write about the processes we went through to get the completed product.  Shiv talk about the front end and Jonathan discuss all the processes you did to get the back ned working. 
Process: how did you tackle this problem? Use images and extended captions to explain
the design process and how your ideas evolved. Mention any limitations or relevant theory.


Jonathan 

There were three elements to processing this prototype:

1. Touch interaction
1. Unity back-end (C# that handles the result of the interaction)
1. PHP on the server that handles requests

How it started off was attacking the touch interaction problem, as we required multiple interactions at the same time without them breaking each-other. 

At first I looked into writing all these gestures myself, this took unacceptably long.


So I managed to find a code base for unity called TouchScript (https://github.com/TouchScript/TouchScript/wiki) this allowed all gestures to be fully functional without arduous coding sessions, although the way to setup this code base in different environments is not well documented. 


Next came the C# back-end within unity, this was simple but the multi-touch functionality would break at random points during testing phases. This area was just a learning experience with Unity's methods. 


Finally to the PHP, this needed a zone to be setup dailyplanet.uqcloud.net with public access on the front end. This part was solely for gathering Twitter data as the API I used for News (NewsAPI.org) was handled within our Unity's back-end.


As an example request to our back end, it needs a Geocode (world position) and a search term, so "dailyplanet.uqcloud.net/search.php?term=hello&geocode=-21.654321,77.654321,200mi" is a valid request that would print the results for me to grab using a WWW method within Unity. 