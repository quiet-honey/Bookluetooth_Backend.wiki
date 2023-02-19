|메소드|경로|설명|
|------|---|---|
|GET|/review/uid/:userid|사용자 ID로 리뷰 조회|

## Request Header
<pre>
<code>{
        "Content-Type" : "application/json"
}</pre>
</code>

## Response
### `<Success>`
<pre>
<code>{
    "status": 200,
    "message": "리뷰 정보 가져오기 성공",
    "data": {
        "reviewinfo": [
            {
                "reviewId": "0",
                "userId": "1",
                "reviewDate" : "1234-12-12 12:12:12",
                "bookIsbn" : "012-34-567890-1-2",
                "reviewContent" : "Hello 123 1234",
                "bookPoint" : 4.2,
                "bookTitle" : "Hello",
                "bookImage" : "https://example.com",
                "bookAuthor" : "김철수"
            }
        ]
    }
}</code>
</pre>
### `<Fail>`
<pre>
<code>{
    "status": 400,
    "message": "Internal Server Error"
}</code>
</pre>