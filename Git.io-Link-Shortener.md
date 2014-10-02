One of the more interesting "hidden" features of Github is the ability [to create a `Git.io` shortened link](http://git.io)! This service is only for Github links, and was developed by [technoweenie and atmos](https://github.com/blog/985-git-io-github-url-shortener) as an experiment with Riak and [Guillotine.](https://github.com/technoweenie/guillotine)

This link shortener will probably last about as long as Github exists; unlike other services.

However, you can set your own vanity shortened URLs, using a secret CURL command (on bash):

	$ curl -i http://git.io -F "url=https://github.com/technoweenie" \
	    -F "code=t"
	HTTP/1.1 201 Created
	Location: http://git.io/t


Source: [Github - Git.io Link](https://github.com/blog/985-git-io-github-url-shortener)