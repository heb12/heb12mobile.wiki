# Setting up the Files
To run and debug Heb12 Mobile, you will need to download and install Android Studio. You can find the website over [here](https://developer.android.com/studio/).

First, you must download the [source](https://github.com/heb12/heb12-mobile/archive/master.zip) from Github and unzip it somewhere. The rest of the setup should be relatively simple. Launch Android Studio, Click File, Open, and open the folder that you unzipped.
## Modifying
There are 2 main parts of Heb12 Mobile, one is the main bible interface, which was created in Html5. The other part, which was written in Java, loads the Html5 files into an webview and also uses has a Javascript interface. 
### The Javascript Interface
The Javascript interface acts as a bridge between the JS and the Java code.
Using the Javascript interface is pretty simple. The following JS code would make a toast (small feedback message) from the javascript.js file:

```javascript
interface.exec("toast", "Hello, World!");
```

The first parameter defines the action, and the second parameter is the data string. Below are some more examples that make use of the Javascript interface.

```javascript
interface.exec("copy", "String to be copied to clipboard"); // Copies a string to the clipboard

interface.exec("share", "Share me!"); // Allows user to share text with others

interface.exec("other", "close"); // Closes the app

interface.exec("write", "Hello, World!"); // Write to the config file. Warning: Updating config file contents may cause the app to crash.
```
