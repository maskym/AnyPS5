# libSceJsc

## add Functional

- [JSWeakObjectMapCreate and JSWeakObjectMapClear](../../../core/libs/prx/libSceJsc/src/ApiBridge.cpp) (libSceJsc) - not compared with a console module. Create forwards to libSceNKWebKit like the bridge entry above. Both follow pinned [JSWeakObjectMapRefPrivate.cpp](https://github.com/WebKit/WebKit/blob/73a35b43be7ae44c084885bd3fa4b403e59723c8/Source/JavaScriptCore/API/JSWeakObjectMapRefPrivate.cpp#L40-L95). The map belongs to the context, as WebKit registers it with the global object, and the destroyed callback runs once with the map and private data when the context is destroyed, where WebKit runs it when the collector destroys the global object. A null context or callback throws where WebKit faults. Clear ignores its arguments and returns true, as in WebKit. Closes when: compared with a console module.

## remove | `JSWeakObjectMapClear` | `x94EvR+FAZc` |
