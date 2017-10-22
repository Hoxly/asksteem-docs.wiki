You can include user search results in your API request with the `types` parameter which defaults to posts only. For example `https://api.asksteem.com/search?q=thekyle&types=user` will return all of the users in the database matching the query "thekyle". 

Here is the JSON response:
```json
{
	"pages": {
		"current": 1,
		"has_previous": false,
		"has_next": false
	},
	"error": false,
	"hits": 1,
	"results": [{
		"type": "user",
		"created": "2017-01-15T03:04:42",
		"followers_count": 627,
		"rep": 57.35,
		"name": "thekyle",
		"post_count": 290,
		"following_count": 11
	}],
	"time": 0.083
}
```

You can also include post and user results in the same query like so: `https://api.asksteem.com/search?q=thekyle&types=post,user`

Which will return:
```json
{
	"pages": {
		"current": 1,
		"has_previous": false,
		"has_next": true
	},
	"error": false,
	"hits": 165,
	"results": [{
		"type": "user",
		"created": "2017-01-15T03:04:42",
		"followers_count": 627,
		"rep": 57.35,
		"name": "thekyle",
		"post_count": 290,
		"following_count": 11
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
	}],
	"time": 0.097
}
```
