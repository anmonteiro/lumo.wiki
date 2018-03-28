It is unlikely that everything you want to can be done entirely in
ClojureScript; you will almost certainly need to do some work using Node.js
libraries, so that means some interop.

In ClojureScript, interop with JavaScript occurs using the `js/` prefix.

For example, to invoke the JavaScript [`process.exit`][proc-exit] function,
simply add a `js/` prefix:

```clojure
(defn exit [code]
  (js/process.exit code))
```

You can also use the `:require` option to add an entire JavaScript module as if
it were a ClojureScript namespace.

```clojure
(ns config.gen
  (:require fs
            [cljstache.core :refer [render]]))

(defn render-template
  [source-path output-path render-data]
  (let [source-text (fs/readFileSync source-path)
        rendered (render source-text render-data)]
    (fs/writeFileSync output-path rendered)))
```

This example requires the Node [fs (File System)][fs] module as `fs`, then
invokes functions exported by the module.

For a complete walkthrough of ClojureScript syntax and interop, see:

 - [ClojureScript-Syntax-in-15-minutes](https://github.com/shaunlebron/ClojureScript-Syntax-in-15-minutes) - Shaun Lebron
 - [ClojureScript: JavaScript Interop](http://www.spacjer.com/blog/2014/09/12/clojurescript-javascript-interop) - Rafal Spacjer
 - [ClojureScript Interop](https://lambdaisland.com/episodes/clojurescript-interop) - Lambda Island
  
[proc-exit]: https://nodejs.org/dist/latest-v8.x/docs/api/process.html#process_process_exit_code
[fs]: https://nodejs.org/dist/latest-v8.x/docs/api/fs.html
