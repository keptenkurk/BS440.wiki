This Wiki page describes how to create an account on Google Fit and credential json file which enables our application to write data to it.

Register to Google fit at the Google Fit app with your privat Google account. You can now use Google fit by manually adding work-out results etc. To have the BS440 program store data into our Google fit we need to create a credentials json. 
To do so you can follow these steps:<br><br>
1. Create a project in [Googles development console](https://console.developers.google.com/flows/enableapi?apiid=fitness) and enable the fitness API. Keep your product and project name the same. (see issue #13)<br><br>
2. Create an OAuth client ID with Other UI type and select User data. Copy the client id and client secret.<br><br>
3. Run the python program auth_google.py on de device of your choice which supports python and has a browser (i used my Windows PC for this). You might need to install the oauth2client first with "pip install --upgrade oauth2client".<br> 
Run auth_google.py with these parameters (all in one line, url included):<br>
python auth_google.py [GOOGLE CLIENT ID] [GOOGLE CLIENT SECRET] https://www.googleapis.com/auth/fitness.body.write<br> 
Replace [GOOGLE CLIENT ID] with your ID and [GOOGLE CLIENT SECRET] with your secret.<br>
This should start your browser asking you to permit writing to Google Fit. Click yes.<br>
The browser then shows some kind of succes message (forgot the exact phrase) and stores a file goole.json in your current directory.<br><br>
4. Copy and rename this file to the BS440 directory on the Pi and refer to this file in BS440google.ini in the user section for the user this account belongs to.<br><br> 
5. You're done!<br>