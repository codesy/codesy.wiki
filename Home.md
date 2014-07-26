Welcome to the codesy wiki! Right now we're just planning our API. The format here is inspired by [wordnik's developer docs](http://developer.wordnik.com/docs.html#!/wordList/getWordListByPermalink_get_2).

# bid
## `GET /bid`
Given a bug's url, returns the Bid object for it. If `Cookie` header contains a valid authenticated session, returns the user's bid with a link to PUT a new bid. If not, returns an empty object with a link to POST a bid.
### Parameters
|Type|Parameter|Description|
|----|---------|-----------|
|header|Cookie|Authenticated session data|
|query|url|URL of bug|
### `Content-Type`s
* `text/html`
```
    <form action="/bid" method="post|put">
      <input type="text" name="offer" value=""/>
      <input type="text" name="ask" value=""/>
      <input type="submit" />
    </form>
```
* `application/json`
```
    {
     "url": <url>,
     "ask": <ask>,
     "offer": <offer>
    }
```