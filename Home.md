# nodeJsProject 

##Overview

This project is a multiplayer pictionary game made with HTML5/CSS3/JS and nodeJS/express/socket.io technologies.

The project was made to be read by french people, sorry for the french commentaries inside the code.

##Architecture

The website is separated on two interfaces, the first one is the lambda user GUI, and the second one is the administrator view.

###Classic user

The classic user website is separated in 3 parts :

1. The first one is the canvas where all user which are in the same channel can draw.

[[images/canvas.png]]

2. The second one is the chat part where the user can switch channel and speak with other users.

[[images/chat.png]]

3. The last part appear only when the all the users are ready to play and have clicked on the _Im Ready_ button. This part contains the images, categories and samples which are in the DB.

[[images/pict1.png]]

[[images/pict2.png]]


###Administrator

To manage the pictionary database an Administrator panel is available. The administrator webview can be accessed by entering the correct username and password (this project is not about security, therefore only few security checks are done).

Then you will have two pages :

1. The settings and DB request page, in this page you can make your own SPARQL request to gather more data into the DB, the result (if confirmed by administrator) will be added to the DB and saved into files (as JSON data). In the top of this page you can also manage the pictionary rules like the minimum players number to play and how much time did they have per round.

[[images/requestCenter.png]]

[[images/Settings.png]]

2. The second part is made to manage your DB. It can happen that you don't want to keep some result, or some results are duplicate. An filter already exist but duplication can pass through the filter if you have for example the same movie but the name is in chinese for the first and in english for the second. This page let you manage the data inside the DB, you can delete the elements that you don't want anymore.

[[images/resultBottom.png]]

####Thank you for your time and have fun !