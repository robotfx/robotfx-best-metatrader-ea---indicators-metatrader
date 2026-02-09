<div class="post-body post-content">
<style>
        form { margin-bottom: 25px; background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); display: flex; align-items: center; gap: 10px;}
        input[type="text"] { flex-grow: 1; padding: 10px 15px; border: 1px solid #ccc; border-radius: 5px; font-size: 1rem; }
        button { padding: 10px 20px; background-color: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 1rem; transition: background-color 0.2s ease; }
        button:hover { background-color: #0056b3; }
        #results, .widget .post-body li { margin-top: 10px; background: #fff; padding:10px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
  .widget .post-body li {list-style-type: none; padding:0;}
  .widget .post-body li a {display:inline-block; width:100%; height:100%; padding:5px;}
  .widget .post-body li a:hover {color:#fff; background:#5a7174;}
        .result-item { margin-bottom: 15px; padding-bottom: 15px; border-bottom: 1px dotted #eee; display: flex; align-items: flex-start; gap: 15px; }
        .result-item:last-child { border-bottom: none; margin-bottom: 0; padding-bottom: 0; }
        .result-item a { color: #007bff; text-decoration: none; font-size: 1.1rem; font-weight: bold; margin-bottom: 5px; display: block; }
        .result-item a:hover { text-decoration: underline; color: #0056b3; }
        .result-description { font-size: 0.9rem; color: #555; line-height: 1.4; margin-bottom: 5px;}
        .result-thumbnail { width: 80px!important; height: 80px!important; object-fit: cover!important; border-radius: 4px!important; flex-shrink: 0!important; background-color: #f0f0f0!important; }
        .result-content { flex-grow: 1; }
        .loading-message { text-align: center; color: #666; font-style: italic; }
        .no-results { text-align: center; color: #666; }

        /* Spinner Styles */
        .spinner {
            border: 4px solid rgba(0, 0, 0, 0.1);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border-left-color: #007bff;
            animation: spin 1s ease infinite;
            position: absolute;
            top: 50%;
            left: 50%;
            margin-top: -18px; /* Half of height */
            margin-left: -18px; /* Half of width */
            z-index: 10;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .hidden {
            display: none !important;
        }
    </style>
<form id="searchForm">
<label for="searchInput" style="display:none;">Search Sitemap:</label>
<input autofocus="" id="searchInput" placeholder="Search pages (e.g., fibonacci, renko)" type="text"/>
<button type="submit">Search</button>
</form>
<div id="results">
<p class="loading-message">Loading sitemap data...</p>
<div class="spinner hidden" id="spinner"></div> </div>

<div id="latest-pages">
<ul id="latest-pages-a">
<li>Loading latest EA / Indi...</li>
</ul>
</div>

<style>
  #latest-pages-container {
    padding: 15px;
    border: 1px solid #ddd;
    background-color: #f8f8f8;
    margin-bottom: 20px;
  width:90%;
  }
  #latest-pages-container h3 {
    margin-top: 0;
    color: #333;
  }
  #latest-pages-a {
    list-style-type: none;
    padding: 0;
  }
  #latest-pages-a li {
    margin-bottom: 5px;
  }
  #latest-pages-a a {display:inline-block; text-transform:uppercase;
  width:100%;
    text-decoration: none;
      padding: 5px 10px 5px 25px;
  }
  #latest-pages-a a:hover {
    text-decoration: underline;
  }
</style>



</div>