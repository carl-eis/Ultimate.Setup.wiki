# Debugging Chrome

Launch a debuggable instance of Chrome using the following command:

Mac: 
```
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --no-first-run --no-default-browser-check --user-data-dir=$(mktemp -d -t 'chrome-remote_data_dir')
```

Windows
```
chrome.exe --remote-debugging-port=9222 --no-first-run --no-default-browser-check
```

# Useful Links

- [Launch a debuggable instance of Chrome](https://developer.mozilla.org/en-US/docs/Tools/Remote_Debugging/Chrome_Desktop)
- [Using Webstorm to debug a Chrome application](https://blog.jetbrains.com/webstorm/2018/01/debugging-javascript-with-webstorm-2017-3/)
- [Debugging Javascript in Chrome](https://www.jetbrains.com/help/webstorm/debugging-javascript-in-chrome.html)

