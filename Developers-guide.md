# Useful information

### Slow start-up in Visual Studio Debug mode
It took me about 30 seconds for Visual Studio to start PlusServer in debug mode.
I searched on the web and found (http://stackoverflow.com/questions/589338/slow-debugging-issue-in-visual-studio) that I should delete the .suo and .ncb file to resolve this. I removed these files and now the application starts in debug mode immediately.
