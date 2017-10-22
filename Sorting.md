The AskSteem API provides two parameters to help control sorting of search results. These are `sort_by` and `order`. 
* `sort_by` - takes the name of a numerical indexed field that should be sorted such as `children` or `net_votes`.
* `order` - describes how the field specified in `sort_by` should be ordered and can take either `asc` or `desc` (defaults to `desc`)

For example:
`https://api.asksteem.com/search?q=asksteem&sort_by=net_votes&order=desc`
will query for results related to asksteem then rank them from highest to lowest upvote count.

This returns:
```json
{
	"pages": {
		"current": 1,
		"has_previous": false,
		"has_next": true
	},
	"error": false,
	"hits": 325,
	"results": [{
		"summary": "Dear STEEM community,\nI am really excited to finally bring this project to the public. Introducing...\n\n\n\nDTUBE.VIDEO\n\n\nWhat is DTube?\nDTube is an application fully written in javascript, that runs in the browser, that allows you to upload and watch videos on top of the IPFS Network. Moreover, it uses STEEM as a database and enables earning rewards from your uploads.\nThis might ring a bell for those who remember the SteemQ project announcement, which made almost five thousand dollars in rewards, ",
		"children": 1275,
		"created": "2017-08-11T16:54:00",
		"tags": ["video", "dtube", "steem", "ipfs", "decentralization"],
		"permlink": "introducing-dtube-a-decentralized-video-platform-using-steem-and-ipfs",
		"net_votes": 2752,
		"title": "Introducing DTube: a decentralized video platform using STEEM and IPFS",
		"type": "post",
		"author": "heimindanger"
	}, {
		"summary": "\n\n\n\nCovered this Hangout\n\n\n\n@cm-steem of Gridcoin\n\nWhat is Gridcoin?\nGridcoin (Ticker: GRC) is a decentralized, open source math-based digital asset (cryptocurrency). It performs transactions peer-to-peer cryptographically without the need for a central issuing authority.\n    Gridcoin was the first block chain protocol that delivered a working algorithm that equally rewards and cryptographically proves solving BOINC (Berkeley Open Infrastructure for Network Computing) hosted work, which can be v",
		"title": "E210 2017-06-09 Beyond Bitcoin - Gridcoin, AskSteem, WhaleShares and Steemfest Dreams!",
		"created": "2017-06-14T16:19:30",
		"tags": ["beyondbitcoin", "gridcoin", "asksteem", "whaleshares", "steemfestdreams"],
		"permlink": "e210-2017-06-09-beyond-bitcoin-gridcoin-asksteem-whaleshares-and-steemfest-dreams",
		"type": "post",
		"net_votes": 458,
		"children": 27,
		"author": "officialfuzzy"
	}],
	"time": 0.161
}
```