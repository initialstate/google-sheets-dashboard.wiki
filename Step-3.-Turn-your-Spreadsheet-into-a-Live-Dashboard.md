Here’s the fun part!

1. Open the sheet that you want to create a dashboard with
2. Go to Tools on the top menu
3. Click Script Editor
<p align="center">
<img width="60%" src="http://ecbiz126.inmotionhosting.com/~initia11/blog/wp-content/uploads/2016/11/Screen-Shot-2016-11-01-at-9.47.10-AM.png"></p>
4. Copy the script below and paste it into the script editor

`javascript
function InitialState(value, signalName) {
if (!signalName) {
signalName = 'UnknownData';
}
//if (value == null || value !== value) { //If I want to have it send Invalid if data is null, undefined or not a number
//value = 'Invalid';
//}
if (value != null && value === value) { //If I want it to just not send a value if it is null, undefined or not a number
var url = 'https://groker.initialstate.com/api/events?accessKey=INSERT_ACCESS_KEY_HERE&bucketKey=INSERT_BUCKET_KEY_HERE&' + encodeURIComponent(signalName) + '=' + encodeURIComponent(value);

UrlFetchApp.fetch(url);
}

return value;
}
`


[<< **Step 2**: Get a Gmail Account](Step-2.-Get-a-Gmail-Account)