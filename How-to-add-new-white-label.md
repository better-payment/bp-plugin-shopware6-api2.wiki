In order to add new white label, there are 2 files to add necessary details:
1. `src/Resources/data/whitelabels.json` - Pay attention to previously added json data, need to add new data with same structure. First key of the json data is shortname for the whitelabel.
```
"new_whitelabel": {
  "test": {
    "api_url": "https://testapi.new_whitelabel.de",
    "dash_url": "https://testdashboard.new_whitelabel.de"
  },
  "production": {
    "api_url": "https://api.new_whitelabel.de",
    "dash_url": "https://dashboard.new_whitelabel.de"
  }
}
```

2. `src/Resources/config/config.xml` - That shortname from json data is required to be added here as drop-down value. Look for `<name>whiteLabel</name>` config name. This is single select input element, where options are list of whitelabels. So add new whitelabel option here to enable it to be choses by shop owner who is merchant of this whitelabel.
```
<option>
    <id>new_whitelabel</id>
    <name>New whitelabel</name>
</option>
```