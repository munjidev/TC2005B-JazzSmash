# Welcome to Jazz Smash!

This is the GitHub project site for our web-based Rhythm Game _Jazz Smash_, created for the Percussive Arts Society as a class project for TC2005B - Construccion de Software y Toma de Decisiones. All MySQL schemas, HTML, CSS, JavaScript, and Unity Assets have been uploaded withing their corresponding directory.

A quick demonstration video of the prototype can be found [here](https://youtu.be/kyMsS2j6WlQ).

# Required software

For all platforms, be sure to have node.js and npm installed in order to host a local server.

Also, make sure to download MySQL workbench, as well as MySQL community server (the latter if you are using MacOS) to set up and run the database dump and its corresponding triggers, views, and stored procedure queries. You can find these downloads here: https://dev.mysql.com/downloads/.

We recommend that you also install Visual Studio Code as an IDE to run some of the commands needed to run this program.

# Getting started

After having your MySQL workbench setup, run all of the queries found within the MySQL directory, and then make sure you setup a user by going to Administration > Users and Privileges > Add account", and fill in the same details found within the PAS_api.js file within the Api directory. Then, go to the "Schema privileges" tab, add an entry dubbed "jazzsmash", and check all of the Object Rights. Make sure to hit Apply next.

After navigating to the /api/ directory found within the "Website" directory with your terminal, run "node PAS_api.js" or "node /DirectoryPath/PAS_api.js" to start a local server.
