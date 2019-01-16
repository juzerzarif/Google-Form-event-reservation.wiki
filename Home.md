# Welcome to the Google-Form-event-reservation wiki!

In this wiki, I'm going to try and explain how this script works, so someone can try to fix things if they break. 

First things first, to get to the script that runs when you submit the form, open up the form in the hall's Google Drive and click on the menu button (3 dots) on the top right and go to `<> Script Editor`. That will open up the Google Apps Script editor. Now if you are not a programmer take your hands off the keyboard/mouse and go find one to look at this, you'll almost certainly fuck it up if you don't know what you are doing.

Hello fellow programmer, the error/failure email should at least give you a basic idea of what went wrong but if you want the exact error with the line numbers and everything, go to [https://script.google.com/home/executions](https://script.google.com/home/executions). The code is decently documented so you shouldn't have too much trouble finding your way around the codebase but I'll still cover some of the errors that I can predict happening.