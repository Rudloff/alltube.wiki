A JSON API is available at `http://alltubedownload.net/json.php`.

The only required GET parameter is `url` which can be either:
* The URL of a page containing a video
* A keyword to search on Youtube

###Response
If the request fails, it will return a JSON object with two properties:
* _success_ (boolean): set to false if the request fails
* _error_ (string): error returned by youtube-dl

If the request succeeds, it will return a JSON object with many useful properties:
* _webpage_url_ (string): the URL of the webpage requested
* _url_ (string): the URL of the video to download
* _title_ (string): the title of the video
* _thumbnail_ (string): the URL of the video's thumbnail (if available)
* _description_ (string): the description of the video (if available)
* _formats_ (object): a list of available formats
* _format_id_ (string): the ID of the default format
* _\_filename_ (string): suggested filename for the video

For the full list of JSON properties, have a look at [http://rg3.github.io/youtube-dl/](youtube-dl)'s documentation.