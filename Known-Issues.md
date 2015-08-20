## Facebook

### Sharing on "Facebook Browser" through FB.ui (providers `fb_ui`, `stream_share`, `fb_ui_feed`) on Android 4.1-4.4 
Lost an additional parameter (second and others) in the sharing link

```ruby
# For example
http://www.example.ua/path1/path2/3?utm_source=some_source&utm_campaign=some_campaign&utm_medium=some_medium
# became
http://www.example.ua/path1/path2/3?utm_source=some_source
```

***