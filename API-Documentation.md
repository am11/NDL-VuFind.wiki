Welcome to the NDL-VuFind wiki!

# Source Location:
We have used `web/apiscripts` directory for all API related files. Following is the structure:

```
html
  \
   web
     \
      apiscripts
          \
           index.php
          \
           key_factory.php
          \
           singleton.php
          \
           singleton.php
```

# Configuring httpd:
To configure the paths, first modify the rewrite rules. The quick way is to remove the existing rules from `httpd-vufind.config` as shown in the following diff:

```diff
--- a/httpd-vufind.conf
+++ b/httpd-vufind.conf
@@ -22,13 +22,7 @@ Alias /vufind /usr/local/vufind/web
     # backreferences.  This prevents encoding problems caused by special characters
     # like & if they show up in ids.  Note that the flag doesn't work in some
     # versions of Apache prior to 2.2.12; if you run into trouble, try upgrading.
-    RewriteRule   ^(MyResearch)/([^/]+)/(.+)$   index.php?module=$1&action=$2&id=$3   [B,L,QSA]
-    RewriteRule   ^(Record)/([^/]+)/(.+)$       index.php?module=$1&id=$2&action=$3   [B,L,QSA]
-    RewriteRule   ^(Record)/(.+)$               index.php?module=$1&id=$2             [B,L,QSA]
-    RewriteRule   ^(Collection)/([^/]+)/(.+)$   index.php?module=$1&collection=$2&action=$3   [B,L,QSA]
-    RewriteRule   ^(Collection)/(.+)$           index.php?module=$1&collection=$2             [B,L,QSA]
-    RewriteRule   ^(List)/(.+)$                 index.php?module=$1&id=$2             [B,L,QSA]
-    RewriteRule   ^([^/]+)/(.+)$                index.php?module=$1&action=$2         [B,L,QSA]
+
   </IfModule>
```

# Installing YAML extension in CentOS:

```bash
sudo su
yum install libyaml-devel
cp /usr/lib64/libyaml.so /usr/bin/libyaml.so
pecl install -f yaml-1.1.1

# in /etc/php.ini add extension=yaml.so  (not libyaml.so, which is weird!)
```

# URL Structure:

## Basic format:

```css
http://url/?{json serialized arguments}
```

## Arguments:

| Argument | Required | Description |
| --------- | :--------: | ---------------------|
| api-key <del><br />(or anti-forgery-token)</del> | Yes | The API key will be sent to the server for each request. <del>the first time, and the server will respond with `anti-forgery-token` intermittently.<br /> If the key or token is missing, the request will be denied. <br />If the token is sent intermittently, the subsequent requests should contain the token.</del><br />Note: This behavior is prone to change. |
| method | Yes | The API method to be called.<br/> Available options are: `getContentTypes`, `getSearchTypes` `getSearchResults` and `getReadingList`.<br />Note: The value should be lowercased. |
| output-format | Yes | The resultant output will be serialized in this format.<br/> Available options are: `json`, `xml` and `yaml` (or `yml`).<br />Note: The value should be lowercased. |
| content-type | Yes if `getSearchResults` is called | An array of content-type to search against. The list of content types can be availed by calling `getContentTypes`. One of the type is required for `getSearchResults`. |
| search-group | Yes if `getSearchResults` is called | It is a wrapper to define search groups and association between them. |
| group-association | No | Each group can have logical association defined: `and`, `or`.<br />The default is `and`. |
| group-items | No | It is an array of search groups. |
| term-group | No | A wrapper to define array of `search-term` and `search-type` tuples. |
| search-term | No | Term to be searched. It is an array of keyword or partial phrases. |
| search-type | No | The default search type is *AllFields*. To get list types, call `getSearchTypes` method and set one of the available type as value. |
| term-association | No | Each `search-term` can have logical association defined: `and`, `or`, `not`.<br />The default is `and`. |

# Examples:

### Get Search-Types list:

```json
http://url?{"api-key":"xxx-xxxx-xxx","method":"getSearchTypes","output-format":"xml"}
```

### Get Content-Types list:

```json
http://url?{"api-key":"xxx-xxxx-xxx","method":"getContentTypes","output-format":"json"}
```

### Search Results:

```json
{
  "api-key": "xxx-xxxx-xxx",
  "method": "getSearchResults",
  "output-format": "yaml",
  "content-type": ["1/Sound/SoundRecording/"],
  "search-group":
  {
    "group-association": "or",
    "group-items":
    [
      {
        "term-group":
        [
          {
            "search-term": "udk",
            "search-type": "Classification"
          },
          {
            "search-term": "test",
            "search-type": "Title"
         }
        ],
        "term-association": "or"
      },
      {
        "term-group":
        [
          {
            "search-term": "Ylioppilastutkintolautakunta",
            "search-type": "Author"
          }
        ]
      }
    ]
  }
}
```

The minified JSON will look like:

```json
{"api-key":"xxx-xxxx-xxx","method":"getSearchResults","output-format":"yaml","content-type":["1/Sound/SoundRecording/"],"search-group":{"group-association":"or","group-items":[{"term-group":[{"search-term":"udk","search-type":"Classification"},{"search-term":"test","search-type":"Title"}],"term-association":"or"},{"term-group":[{"search-term":"Ylioppilastutkintolautakunta","search-type":"Author"}]}]}}
```

The encoded URL for minified JSON will become:

```css
http://url/?%7B%22api-key%22%3A%22xxx-xxxx-xxx%22%2C%22method%22%3A%22getSearchResults%22%2C%22output-format%22%3A%22yaml%22%2C%22content-type%22%3A%5B%221%2FSound%2FSoundRecording%2F%22%5D%2C%22search-group%22%3A%7B%22group-association%22%3A%22or%22%2C%22group-items%22%3A%5B%7B%22term-group%22%3A%5B%7B%22search-term%22%3A%22udk%22%2C%22search-type%22%3A%22Classification%22%7D%2C%7B%22search-term%22%3A%22test%22%2C%22search-type%22%3A%22Title%22%7D%5D%2C%22term-association%22%3A%22or%22%7D%2C%7B%22term-group%22%3A%5B%7B%22search-term%22%3A%22Ylioppilastutkintolautakunta%22%2C%22search-type%22%3A%22Author%22%7D%5D%7D%5D%7D%7D%0A
```

