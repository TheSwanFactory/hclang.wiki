HC uses a version of [applicative-parsing](https://kseo.github.io/posts/2014-01-16-applicative-parsing.html), which is similar to [monadic parsing](http://stackoverflow.com/questions/7861903/what-are-the-benefits-of-applicative-parsing-over-monadic-parsing).

# Terminals

```javascript
export const terminals: Context = {
 '(': Push(FrameGroup),
 ')': Pop(FrameGroup),
 '[': Push(FrameArray),
 ']': Pop(FrameArray),
 '{': Push(FrameLazyGroup),
 '}': Pop(FrameLazyGroup),
 ',': Finish(FrameExpr),
 ';': Finish(FrameStatement),

};
terminals[Frame.kEND] = Finish();
```
Those methods all return [factory functions](https://visualstudiomagazine.com/blogs/tool-tracker/2015/12/factory-functions-typescript.aspx) which instantiate those classes using the current state.
