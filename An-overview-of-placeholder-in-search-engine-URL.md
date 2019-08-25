
You can precisely control the search result  with using the placeholders in search engine URL. These placeholder will be substituted with more useful content.

|  Placeholder| Content  | 
|  ----  | ----  |
| %s  | Your selection |
| %x  | equal to _site: **site address** %s_  |

If the selection can be recognized as URL, the following placeholders will be available.

| Placeholder | Content  | Example | Description |
|  ----  | ----  | ---- | ---- |
| %o  | the protocol of URL | _https:_ or  _http:_ |  |
| %d | primary domain | example.com |  |
| %h | secondary domain | a.example.com | %h becomes primary domain if secondary domain isn't exist |
| %p | the path name with parameter | a/path-to-img?id=1 | supposing that the whole URL is _https://example.com/a/path-to-img?id=1_

_%s_, _%x_, _%o_, _%d_, _%h_, _%p_ will be encoded  with `encodeURIComponent()`

You can access the unescaped data such as  _%H_.  the rule is that using the uppercase instead of lowewrcase in placeholder. 

For example, %S, %X, %O, %D, %H, %P