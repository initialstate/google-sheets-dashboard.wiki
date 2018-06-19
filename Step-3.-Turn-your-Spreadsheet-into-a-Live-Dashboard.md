Here’s the fun part!

1. Open the sheet that you want to create a dashboard with
2. Go to Tools on the top menu
3. Click Script Editor
<p align="center">
<img width="60%" src="http://ecbiz126.inmotionhosting.com/~initia11/blog/wp-content/uploads/2016/11/Screen-Shot-2016-11-01-at-9.47.10-AM.png"></p>

4. Copy the script below [or from the repo](https://github.com/initialstate/google-sheets-dashboard/blob/master/google-sheets-script.js) and paste it into the script editor

```javascript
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
```

5. Edit script by inserting your access key where it says, “INSERT_ACCESS_KEY_HERE”
6. Edit script by inserting your bucket key where it says, “INSERT_BUCKET_KEY_HERE”

<img width="100%" src="http://ecbiz126.inmotionhosting.com/~initia11/blog/wp-content/uploads/2016/11/Screen-Shot-2016-11-01-at-9.47.52-AM.png">


>Note: I wanted to make sure that if for some reason the spreadsheet came up with an error or a number that is null, undefined or not a number that it wouldn’t send any data and make my dashboard look strange. So I used the line:
```javascript
if (value != null && value === value) { //If I want it to just not send a value if it is null, undefined or not a number
```

>If you want it to send the word “invalid” to your dashboard if it has a number that is null, undefined or not a number then you can use the couple lines that I commented out below. To do this, just erase the slashes before if, value, and the closing bracket and comment out (with forward slashes) the other lines above.

```javascript
//if (value == null || value !== value) { //If I want to have it send Invalid if data is null, undefined or not a number
//value = 'Invalid';
//}
```

7. Go back to your spreadsheet and use your function. Here I’ve just created a test sheet with data from total views on one of my personal websites. You can see that I created a daily, monthly and total view column. For the sake of this example, I am just calculating monthly and total views. I put this formula in my total views cell:

`=InitialState(SUM(B:B),D1)`

<p align="center">
<img width="40%" src="http://ecbiz126.inmotionhosting.com/~initia11/blog/wp-content/uploads/2016/11/Screen-Shot-2016-11-01-at-9.53.29-AM.png"></p>

**Further explanation:**

You’ll see that I’m sending the value of the SUM of all the cells in column B to Initial State, and it’s going use the signal name (and land in the tile named) ‘Total Views’ which is indicated by the D1 cell in the formula. This is mapped out in our custom script at the very beginning:

`function InitialState(value, signalName)`

**Conclusion:**

Now you can take ANY data from your spreadsheets and automatically create a dashboard with them! This is great to keep track of data from business uses, personal budgeting, or anything else you want to keep track of in an automatically populated data visualization.

[<< **Step 2**: Get a Gmail Account](Step-2.-Get-a-Gmail-Account)