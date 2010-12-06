1. Install [ISAPI_Rewrite Lite v3](http://www.helicontech.com/isapi_rewrite/).
2. At root of website, create an empty `options.txt`.
	1. If your website uses authentication, placing this file outside of your website is a good idea.  That way the OPTIONS request doesn’t need to worry about authentication.
3. Go to the IIS Manager.
4. Select the website where you placed options.txt.
5. Depending on your version of IIS
	* IIS7
		1. Click on Content View at the bottom.
		2. In the list, right click on `options.txt` and choose Switch to Features View.
		3. Go into HTTP Response Headers.
	* IIS6
		1. In the content pane, right click on `options.txt` and go to Properties.
		2. Go into the HTTP Headers tab.
6. Add the appropriate headers:
	1. `Access-Control-Allow-Origin`: *
	2. `Access-Control-Allow-Methods`: GET, PUT, POST, DELETE, OPTIONS
	3. `Access-Control-Allow-Headers`: X-Requested-With, Authorization, X-Authorization, X-Authorization-Mode, User-Agent, Accept, Content-Type, If-Match, Cookie
		* NOTE: You MUST specify headers.  A wildcard does not appear to work.
	4. `Access-Control-Max-Age`: 1728000
		* Although this is supposed to tell the browser to cache the preflight response, it does not appear to currently be supported.
	5. `Access-Control-Allow-Credentials`: true
		* If using native XMLHttpRequest credentials.  Note, this will require an actual domain to be specified in the `Access-Control-Allow-Origin` header, and not a wildcard.
7. A couple more header needs to be added, but instead of adding it to a file, we need to add it to the website that is serving the cross domain request.  Follow the procedure as before to add the following header to the website.
	1. `Access-Control-Allow-Origin`: *
	2. `Access-Control-Allow-Credentials`: true
		* If using native XMLHttpRequest credentials.  Note, this will require an actual domain to be specified in the `Access-Control-Allow-Origin` header, and not a wildcard.
8. Open up the ISAPI_Rewrite Manager.
9. Choose to Edit the configuration.
10. Add the following rules:
		
		RewriteCond %{REQUEST_METHOD} OPTIONS
		RewriteCond %{REQUEST_URI} \/sdata\/
		RewriteCond %{HTTP:Origin} .+
		RewriteRule (.*) /options.txt
		
		RewriteCond %{REQUEST_METHOD} OPTIONS
		RewriteCond %{REQUEST_URI} \/sdata\/
		RewriteCond %{HTTP:Origin} .+
		RewriteHeader METHOD OPTIONS GET
11. Apply the configuration.