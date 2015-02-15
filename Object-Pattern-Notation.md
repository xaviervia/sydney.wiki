```opn
// Fluid form
method:GET,resource:article/[name:**],!private:*,timestamp:*<Number>,body:(title:*,content:*,!*:*),text:"literal text",\*:escaping,public|static:true

// Space separated form
method:GET resource:article/[name:**] !private:* timestamp:*<Number> body:(title:*,content:*,!*:*) text:"literal text" \*:escaping public|static:true

// Line separated form
method:GET
resource:article/[name:**]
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

To be implement as part of the [`object-pattern`](https://github.com/xaviervia/object-pattern)