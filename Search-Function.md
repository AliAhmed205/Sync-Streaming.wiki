# <img width="2.5%" src="https://github.com/AliAhmed205/API-2324/assets/118130116/2f3e7142-cc57-4bd0-8661-413ab548c60d"> Search Function 

<p>I've created a search navigation section for a web page. Within the section, there's a form element with the id "search-form", designed to handle search queries. Upon submission, the form data will be sent to the URL "/results/search" using the "get" method. This form includes an input field of type "search" with the name "term" for users to enter their search queries. Additionally, there's a label element associated with the input field, though it's currently empty. Lastly, a button with the id "cancelButton" is provided, displaying an "X" symbol to signify cancelation or closure of the search functionality. It's visually appealing and functional search interface for users to search for movies on Sync.</p>

<p>
<img width="312" alt="Scherm­afbeelding 2024-04-23 om 01 42 37" src="https://github.com/AliAhmed205/API-2324/assets/118130116/70954d64-774a-47aa-b08d-270d54b16e28">
<img width="313" alt="Scherm­afbeelding 2024-04-23 om 01 44 17" src="https://github.com/AliAhmed205/API-2324/assets/118130116/03ee1f25-bed3-4ba1-a262-034edc70b3df">
</p>

## Server 
<p>In this route handler defined for the "/results/search" endpoint in an Express application, I've set up functionality to process search queries submitted by users. When a request is made to this endpoint, the function extracts the search query from the request query parameters using req.query.term. This query is then used to construct a URL for fetching movie search results from the TMDB API. The constructed URL includes the search query, language settings, and authentication headers. A GET request is made to this URL using the fetch API, passing along the necessary options. Upon receiving a response, the JSON data is extracted using the .json() method. The retrieved data is filtered to include only movies with a valid poster image, and then rendered using an EJS template named "results.ejs". The rendered view displays the search results along with a title indicating the search query. If any errors occur during this process, they are caught and logged to the console.</p>

```JS
app.get('/results/search', (req, res) => {
  const searchQuery = req.query.term

  const urlSearch = `https://api.themoviedb.org/3/search/movie?query=${searchQuery}&include_adult=false&language=en-US&page=1`
  const options = {
    method: 'GET',
    headers: {
      accept: 'application/json',
      Authorization: `Bearer ${process.env.MOVIEDB_TOKEN}`
    }
  }

  fetch(urlSearch, options)
    .then(res => res.json())
    .then(data => {

      const searchResults = data.results.filter(movie => 
        movie.poster_path !== null
        ) // Filter films die vóór het jaar 2000 zijn en een poster hebben
        console.log(searchResults)
      
      res.render('results.ejs', {
        title: `Search results for '${searchQuery}'`,
        queryResults: searchResults // Gebruik de variabele searchResults hier
      })

    })
    .catch(err => console.error('error:' + err))
})
```

## EJS - Search function 
```HTML
  <section class="searchNav">
    <form id="search-form" action="/results/search" method="get">
      <label for="searching"></label>
    <input type="search" name="term" id="searching" placeholder="Search for a movie">
  </form>
  <button type="button" id="cancelButton">&#x2715;</button>
  </section>
```
<p>I've selected elements from the HTML document related to the search navigation section using their respective IDs and class names. If the elements are successfully found in the document, two functions are defined: navSearchBar() and cancelSearch(). The navSearchBar() function adds the "active" class to the search navigation section, making it visible to the user, while the cancelSearch() function removes the "active" class, hiding the search navigation section. Both functions are then attached as event listeners to the search icon and cancel button, respectively. When the search icon is clicked, the navSearchBar() function is called, activating the search navigation section. Conversely, clicking the cancel button triggers the cancelSearch() function, deactivating the search navigation section.</p>

## JavaScript 
```JS
const navBar = document.querySelector(".searchNav")
const searchIcon = document.getElementById("searchIcon")
const cancelButton = document.getElementById("cancelButton")

if (navBar && searchIcon && cancelButton) {
    function navSearchBar(){
        navBar.classList.add("active")
    }

    function cancelSearch(){
        navBar.classList.remove("active")
    }

    console.log(searchIcon)

    searchIcon.addEventListener("click", navSearchBar)
    cancelButton.addEventListener("click", cancelSearch)
}
```






