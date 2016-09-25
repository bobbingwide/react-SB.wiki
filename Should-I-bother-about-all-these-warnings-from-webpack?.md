When I built the `bundle.js` file for the Hello World example I received a whole host of messages.
Should I be bothered about these at all? 

```
> chapter1@1.0.0 build C:\apache\htdocs\react\chapter1
> webpack -p --progress --colors

Hash: [1m791d471016af2b267584[22m
Version: webpack [1m1.12.15[22m
Time: [1m26860[22mms
    [1mAsset[22m    [1mSize[22m  [1mChunks[22m  [1m[22m           [1mChunk Names[22m
[1m[32mbundle.js[39m[22m  148 kB       [1m0[22m  [1m[32m[emitted][39m[22m  main
    + 163 hidden modules

[1m[33mWARNING in bundle.js from UglifyJs
Condition always false [./~/fbjs/lib/invariant.js:25,0]
Dropping unreachable code [./~/fbjs/lib/invariant.js:26,0]
Condition always false [./~/fbjs/lib/warning.js:24,0]
Dropping unreachable code [./~/fbjs/lib/warning.js:25,0]
Condition always false [./~/react/lib/ReactDOMComponentTree.js:97,0]
Condition always true [./~/react/lib/ReactDOMComponentTree.js:97,0]
Condition always false [./~/react/lib/ReactDOMComponentTree.js:156,0]
Condition always false [./~/react/lib/ReactDOMComponentTree.js:166,0]
Side effects in initialization of unused variable invariant [./~/react/lib/ReactDOMComponentTree.js:19,0]
Condition always false [./~/react/lib/ReactInstrumentation.js:16,0]
Dropping unreachable code [./~/react/lib/ReactInstrumentation.js:16,0]
Declarations in unreachable code! [./~/react/lib/ReactInstrumentation.js:17,0]
Dropping unused variable ReactDebugTool [./~/react/lib/ReactInstrumentation.js:17,0]
Condition always false [./~/react/lib/ReactElement.js:36,0]
Dropping unreachable code [./~/react/lib/ReactElement.js:37,0]

... 700 more 
```

**Answer:** I didn't know if these were just messages produced when the `--progress` parameter is set.
They weren't, they're produced regardless.
Since it didn't appear to cause any problems I've decided to live with the messages.

Notes: 
- You need to set `NODE_ENV=production` in order to generate production code.
- Running `webpack -p` without setting NODE_ENV=production isn't particularly helpful.
- `-p` is shortcut for `--optimize-minimize`
- See also http://stackoverflow.com/questions/9249830/how-can-i-set-node-env-production-in-windows









