|메소드|경로|설명|
|------|---|---|
|POST|/comment/post|댓글 등록하기|

## Request Header
<pre>
<code>{
        "Content-Type" : "application/json"
}</pre>
</code>

## Request Body
<pre>
<code>{
        "reviewId" : "1234",
        "userId" : "김철수",
        "commentContent" : "댓글 예시 1234 hello"
}</pre>
</code>

## Response
### `<Success>`
<pre>
<code>{
    "status": 200,
    "message": "댓글 등록 성공"
}</code>
</pre>
### `<Fail>`
<pre>
<code>{
    "status": 400,
    "message": "해당 리뷰가 존재하지 않습니다",
    "data": null
}</code>
</pre>