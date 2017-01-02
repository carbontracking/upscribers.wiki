# UpBrowser
* A browser extension UpBrowser that allow the easy navigation and TTS of a html file
  * This would be an extension to the [Firefox Reader View](https://support.mozilla.org/en-US/kb/firefox-reader-view-clutter-free-web-pages) mode or the Google Chrome Reader function.
    * The actual JS code used by Firefox Reader View is [Readability.js](https://github.com/mozilla/readability)
    * There is a good discussion on how the readibility.js rules are applied [here](http://stackoverflow.com/questions/30661650/how-does-firefox-reader-view-operate-ff-version-38-0-5).
  * Navigation by keyboard would be simplified and enhanced
  * It is crucial that phrase by phrase navigation is provided. This will involve parsing the original html to provide some kind of markup that identifies sentences. The discussion linked above seem to indicate that a `para` element must have at least 516 characters in 7 words inside the text which will pose problems for the using Reader View (this may be the dealbreaker that obliges to make an extension that provides alot of the functionality of Reader) 

## Using UpBrowser
* UpBrowser can either be activated in the following ways
  1. When browsing any html page from upscribers
  1. On any webpage once the corresponding Firefox extension is installed