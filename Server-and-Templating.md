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

