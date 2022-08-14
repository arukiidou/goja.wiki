# new-feature guide(ES6/ES2015)
- http://es6-features.org/
- https://github.com/lukehoban/es6features
- https://babeljs.io/docs/en/learn/

# ast-blame

https://github.com/dop251/goja/blame/1444e6b94559325e4baf6c55e4f3c26384fb890f/ast/node.go

# featuresBlackList 

https://github.com/dop251/goja/blob/master/tc39_test.go#L259

```
		"async-iteration",
		"Symbol.asyncIterator",
		"async-functions",
		"BigInt",
		"generators",
		"String.prototype.replaceAll",
		"resizable-arraybuffer",
		"array-find-from-last",
		"regexp-named-groups",
		"regexp-dotall",
		"regexp-unicode-property-escapes",
		"regexp-match-indices",
		"legacy-regexp",
		"tail-call-optimization",
		"Temporal",
		"import-assertions",
		"dynamic-import",
		"logical-assignment-operators",
		"import.meta",
		"Atomics",
		"Atomics.waitAsync",
		"FinalizationRegistry",
		"WeakRef",
		"numeric-separator-literal",
		"Object.fromEntries",
		"Object.hasOwn",
		"__getter__",
		"__setter__",
		"ShadowRealm",
		"SharedArrayBuffer",
		"error-cause",
		"decorators",
		"regexp-v-flag",
		"hashbang",
```

## ES6(ES2016)features

| Feature                              | Implemented? (Yes/No) | issue  |
|--------------------------------------|-----------------------|--------|
| Arrows and Lexical This              | Yes([32956a3](https://github.com/dop251/goja/commit/32956a348b495409051055cc2e2ee8a6d43618c7)) |[#304](https://github.com/dop251/goja/issues/304)|
| Classes                              | Yes([0b5d210](https://github.com/dop251/goja/commit/0b5d2105245750c4ba3305bf31081f36fdca9862)) | [#349](https://github.com/dop251/goja/issues/349)  |
| Enhanced Object Literals             |  |        |
| Template Strings                     | Yes([ce3fee8](https://github.com/dop251/goja/commit/ce3fee827ad0d07530d7cb4e5b91bb8ed89c4f88)) | [#260](https://github.com/dop251/goja/issues/260) |
| Destructuring                        | Yes([a7a3a13](https://github.com/dop251/goja/commit/a7a3a1366b2e7b74058af3de88cc540748d31096))|[#280](https://github.com/dop251/goja/issues/280)|
| Default + Rest + Spread              | Yes([a7a3a13](https://github.com/dop251/goja/commit/a7a3a1366b2e7b74058af3de88cc540748d31096))|[#301](https://github.com/dop251/goja/issues/301)|
| Let + Const                          | Yes([f3cfc97](https://github.com/dop251/goja/commit/f3cfc97811c0b4d8337902c3e42fb2371ba1d524)) |[#179](https://github.com/dop251/goja/issues/179)|
| Iterators + For..Of                  | Yes([9f519f4](https://github.com/dop251/goja/commit/9f519f4c9bf183ad17ff8f46c7050ccbb60b64e2)) |[#177](https://github.com/dop251/goja/issues/177)|
| Generators                           | No                    |        |
| Comprehensions                       |                       |        |
| Unicode                              | * Some Issues         |        |
| Modules                              | No|[#348](https://github.com/dop251/goja/issues/348)|
| Module Loaders                       | No|[#348](https://github.com/dop251/goja/issues/348)|
| Map + Set + WeakMap + WeakSet        | Yes()|[#174](https://github.com/dop251/goja/issues/174)|
| Proxies                              | Yes()|[#175](https://github.com/dop251/goja/issues/175)|
| Symbols                              | Yes()|[#173](https://github.com/dop251/goja/issues/173)|
| Subclassable Built-ins               | Yes()                  |        |
| Math + Number + String + Object APIs |                       |        |
| Binary and Octal Literals            |                       |        |
| Promises                             | Yes([662d3b8](https://github.com/Gabri3l/goja/commit/662d3b8973e254a362eabdc2bc304f121fe0cdde)) | [#178](https://github.com/dop251/goja/issues/178) |
| Reflect API                          | Yes([f3cfc97](https://github.com/dop251/goja/commit/f3cfc97811c0b4d8337902c3e42fb2371ba1d524))|[#181](https://github.com/dop251/goja/issues/181)|
| Tail Calls                           |                       |        |
| Typed Arrays                         | Yes()|[#177](https://github.com/dop251/goja/issues/177)|

## ES2017 and above
- https://github.com/dop251/goja/issues/384 (ES2022)
- https://github.com/dop251/goja/issues/382 ([ES2020](https://2ality.com/2019/08/nullish-coalescing.html))
- https://github.com/dop251/goja/issues/381 (ES2017)
- https://github.com/dop251/goja/issues/350 (ES2020)
- https://github.com/dop251/goja/issues/259 (ES2019)

