The AskSteem API provides an endpoint for searching by objects instead of keywords or phrases. The Related API works by taking an existing post or user as input and finding more posts or users that are similar. 

For example to find posts related to [this](https://steemit.com/steemit/@thekyle/introducing-asksteem-a-steem-search-engine): 
`https://api.asksteem.com/related?author=thekyle&permlink=introducing-asksteem-a-steem-search-engine`

Which would return:
```json
{
	"error": false,
	"time": 3.371,
	"results": [{
		"summary": "\n\n\nHello Steemians,\nToday I'd like to announce that AskSteem now natively supports searching steem users. To ensure consistency we have made the user search functionality just as robust and powerful as post searching and included querying by followers, reputation, wallet balance, and more.  \nUser Search\nIf you'd like to see the new changes without reading about them one by one then check out this video.\n\nHow to Use\nTo start using user searches all you need to do is continue searching on AskSteem",
		"children": 0,
		"created": "2017-06-21T02:08:36",
		"tags": ["asksteem", "steemit", "steem", "steem-dev"],
		"permlink": "new-asksteem-feature-user-search",
		"type": "post",
		"net_votes": 1,
		"title": "New AskSteem Feature: User Search",
		"author": "thekyle"
	}, {
		"summary": "Hello Steemians,\nToday I'd like to discuss the new AskSteem search API which allows developers to build search functionality into their applications. \nThe API currently has two endpoints search and suggestions.\nSearch\nsearch - allows searching for posts on the AskSteem index by keyword, and supports all of the query types listed here.\nEndpoint\nThe search API uses an HTTP endpoint located at \nName|Description|Example\n:-----:|:-----:|:-----:\nq|the search query| search+query\npg| the page of search ",
		"children": 2,
		"created": "2017-07-11T00:49:45",
		"tags": ["asksteem", "steem", "steemit", "steem-dev", "api"],
		"permlink": "asksteem-search-api-docs",
		"net_votes": 10,
		"title": "AskSteem: Search API Docs",
		"type": "post",
		"author": "thekyle"
	}, {
		"summary": "Hello, everyone!\nToday I'm releasing the AskSteem API v1.1 which brings tons of new features for developers to play with in their apps. \nWhat is AskSteem\nAskSteem is a powerful and fast search engine that indexes the steem blockchain. You can find out what AskSteem is capable of here\nWhat is the AskSteem API\nThe AskSteem API is a RESTful HTTP API that allows developers to integrate search functionality into their applications easily. To learn more about the AskSteem API v1.0 read this post.\nWhat",
		"children": 99,
		"created": "2017-08-19T21:44:33",
		"tags": ["asksteem", "steem-dev", "steem", "search", "api"],
		"permlink": "asksteem-api-v1-1-update-user-search-includes-and-sorting",
		"type": "post",
		"net_votes": 410,
		"title": "AskSteem API v1.1 Update - User Search, Includes, and Sorting",
		"author": "thekyle"
	}]
}
```

You can also use the API on users like so:
`https://api.asksteem.com/related?username=thekyle`

Which would return:
```json
{
	"error": false,
	"time": 0.371,
	"results": [{
		"type": "user",
		"created": "2017-08-23T01:39:18",
		"followers_count": 53,
		"rep": 38.71,
		"name": "xtine",
		"post_count": 13,
		"following_count": 39
	}, {
		"type": "user",
		"created": "2017-09-11T22:09:36",
		"followers_count": 212,
		"rep": 38.14,
		"name": "jlcrypto",
		"post_count": 187,
		"following_count": 221
	}]
}
```

This endpoint supports many of the parameters of the search endpoint like `include`,`sort_by`, and `order`.