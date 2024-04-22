# <img width="2%" src="https://github.com/AliAhmed205/API-2324/assets/118130116/cf252a28-4e82-4b45-b3d5-4b2564c2614f"> server Set-up 
<p>I set up an Express server to handle HTTP requests and render views using the EJS templating engine. I initialized the server on port 6660 and loaded environment variables from a .env file. Static files are served from the public directory, and the view engine is set to EJS with views located in the views directory. I defined routes to fetch movie data from The Movie Database (TMDB) API and render it using EJS templates. Error handling middleware is implemented to catch errors during API requests or rendering, and a catch-all route handles 404 errors. Finally, the server listens on the specified port.</p>

```JS 
const express = require('express');
const ejs = require('ejs');
require('dotenv').config();

const app = express();
const port = 6660;

app.use(express.static('public'));

app.set('view engine', 'ejs');
app.set('views', 'views');

// Routes and middleware definitions...
``` 

## <img width="2%" src="https://github.com/AliAhmed205/API-2324/assets/118130116/cf252a28-4e82-4b45-b3d5-4b2564c2614f">  Routes 

<p>Using the app.get() method, I've defined routes for different functionalities. The root route (/) serves as the homepage, while routes like /paramount, /sony, and /disney display movies from specific studios. The /results/search route handles search queries and displays corresponding results. Additionally, the /detail/:movie_id route dynamically fetches and renders detailed information about a specific movie based on its ID. Each route utilizes res.render() to render EJS views, providing users with an engaging browsing experience. Overall, this setup establishes the server's structure and defines routes to serve different pages of the movie-related web application.</p>

```JS
const express = require('express');
const ejs = require('ejs');
const fetch = require('node-fetch');
require('dotenv').config();

const app = express();
const port = 6660;

app.use(express.static('public'));
app.set('view engine', 'ejs');
app.set('views', 'views');

// Root Route
app.get('/', (req, res) => {
  res.render('index.ejs');
});

// Paramount Route
app.get('/paramount', (req, res) => {
  res.render('paramount.ejs');
});

// Sony Route
app.get('/sony', (req, res) => {
  res.render('sony.ejs');
});

// Disney Route
app.get('/disney', (req, res) => {
  res.render('disney.ejs');
});

// Search Results Route
app.get('/results/search', (req, res) => {
  res.render('results.ejs');
});

// Movie Detail Route
app.get('/detail/:movie_id', (req, res) => {
  res.render('detail.ejs');
});

app.listen(port, () => {
  console.log(`Server is running on port ${port}`);
});
```
