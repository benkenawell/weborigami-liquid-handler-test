Running `ori site.ori/test.html` works fine. The liquid loader runs. My values are interpolated/templates rendered.

Running `ori site.ori/posts` gives me all the files with a .md extension from posts/ with a .liquid file extension.  No interpolation or rendering, which I don't think I expect I think point.

Running `ori site.ori/templated`, I expect to see the result of my liquid template having run, but it doesn't.

I've tried

```
templated = Tree.map(posts, Origami.unpack) // a bunch of variations of this

// and

templated = Tree.map(posts, (post) => post({content: "test"}))
```

and I've tried Origami.inline and Origami.plain a little, but I don't think they hold the answer.
