Welcome to the sablono wiki!


# Printing output of React

In browsers with `Symbol` available you cannot print the evaluated `React.createElement` output. To do so add:

```clojure
(when (exists? js/Symbol)
  (extend-protocol IPrintWithWriter
    js/Symbol
    (-pr-writer [sym writer _]
      (-write writer (str "\"" (.toString sym) "\"")))))
```