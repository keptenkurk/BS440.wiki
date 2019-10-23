Google Fit (in Playstore and AppStore) records your daily activity (steps, workouts etc) automatically. You can also provide data manually but even cooler: you can now instruct BS440 to send your recorded weight to Google Fit.<br>

Create a BS440google.ini file in the plugin directory containing the scale users and their associated authentication json to Google Fit, like:

`# The list maybe extended to 8 persons`
`[Person1]`
`username: Jane`
`googleauthfile: /home/pi/BS440/plugins/google_jane.json`

`[Person2]`
`username: Joe`
`googleauthfile: /home/pi/BS440/plugins/google_joe.json`

The Google auth file is expected to reside in the BS440 folder. If you prefer it to be elsewhere provide the full path in the ini file.

