```opn
// Fluid form
method:GET,resource:article/**,!private:*,timestamp:*<Number>,body:(title:*,content:*,!*:*),text:"literal text",\*:escaping,public|static:true

// Space separated form
method:GET resource:article/** !private:* timestamp:*<Number> body:(title:*,content:*,!*:*) text:"literal text" \*:escaping public|static:true

// Line separated form
method:GET
resource:article/**
!private:*
timestamp:*<Number>
body:(
  title:*
  content:*
  !*:*
)
text:"literal text"
\*:escaping
public|static:true
```