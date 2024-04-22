# <img width="2.5%" src="https://github.com/AliAhmed205/API-2324/assets/118130116/132410b6-8f91-487f-927c-de3d619b3f22"> MovieDB 

<p>
I decided to integrate The Movie Database (TMDB) API into my project due to its comprehensive database and strong international focus. TMDB's extensive collection of movie and TV data, coupled with its user-friendly interface, makes it an ideal choice for providing rich metadata and imagery for my application. Additionally, TMDB's active community and reliable platform provide assurance that the data accessed through the API is accurate and up-to-date. Its versatility in supporting multiple languages and its widespread use across 180 countries further solidified my decision, as it ensures that my project can cater to a diverse global audience. Overall, TMDB's combination of robust features, global reach, and trusted reputation made it the perfect API solution for my project's needs.</p> 
<img width="1510" alt="Scherm­afbeelding 2024-04-23 om 01 26 01" src="https://github.com/AliAhmed205/API-2324/assets/118130116/6dba86a7-bbde-499b-977b-e52ee6dfb811">



### Studios-Filter Function

<p>I decided to choose the following studios:</p>
<ul>
<li>Disney</li>
<li>Sony</li>
<li>Paramount</li>
<li>Pixar</li>
<li>Universal Studios</li>
<li>Warner Brothers</li>
</ul> 

<p>These renowned studios offer a array of movies, spanning from timeless classics to favorites. Their catalog ensures that my project can access a diverse selection of films, catering to a wide range of tastes and preferences. Whether users are seeking the latest releases or nostalgic gems from years past, these studios are well-equipped to provide a comprehensive collection of beloved movies that have resonated with audiences over time.</p>

<hr> 

## <img width="2%" src="https://github.com/AliAhmed205/API-2324/assets/118130116/132410b6-8f91-487f-927c-de3d619b3f22">  Fetching the data 

<p>I'll be using node.js to setup my server for later, but I first need to understand how I fetch the data. Through documentation provided by The Movie Database (TMDB), I first visited their "Discover Movie" API endpoint.</p>
 
<img width="300" alt="Scherm­afbeelding 2024-04-23 om 01 21 34" src="https://github.com/AliAhmed205/API-2324/assets/118130116/858a2aae-f064-45fe-8e5a-b8584d293743">

<p>This JavaScript script uses the node-fetch module to make an HTTP GET request to The Movie Database (TMDB) API endpoint for discovering popular movies. It specifies options including the request method, headers, and URL parameters. The script then handles the response by converting it to JSON format and logging it to the console. Any errors that occur during the request are caught and logged as well.</p>



