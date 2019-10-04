# curl
### C-URL, See URL. 'Downloads' a webpage (sourcecode)

     curl 'http://google.com'                     Prints sourcecode of the page
     curl -L 'http://google.com'                  Follow redirects
     curl -o google.html -L 'http://google.com'   Goes to Google and downloads the sourcecode into the file "google.html"
     