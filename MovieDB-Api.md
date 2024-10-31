# <img width="2.5%" src="https://github.com/AliAhmed205/API-2324/assets/118130116/132410b6-8f91-487f-927c-de3d619b3f22"> MovieDB 

<p>
I chose to use The Movie Database (TMDB) API for my project because of its huge, internationally focused collection of movie and TV data. TMDB’s rich metadata, easy-to-use interface, and active community ensure reliable, up-to-date info. Plus, its support for multiple languages and presence in over 180 countries makes it perfect for a diverse audience. TMDB’s features and global reach make it the ideal fit for my project.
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



