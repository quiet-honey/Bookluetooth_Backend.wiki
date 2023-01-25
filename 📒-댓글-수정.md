|메소드|경로|설명|
|------|---|---|
|PATCH|/comment/patch|댓글 수정하기|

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
        "commentContent" : "댓글 예시 1234 hello"
}</pre>
</code>

## Response
### `<Success>`
<pre>
<code>{
    "status": 200,
    "message": "댓글 수정 성공"
}</code>
</pre>
### `<Fail>`
<pre>
<code>{
    "status": 400,
    "message": "댓글 수정 실패"
}</code>
</pre>