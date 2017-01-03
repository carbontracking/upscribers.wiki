# Upscribe : Transcribe 2.0.
* With enough eyes, everyone can read.

## What it is ?
* A set of collaborative web-tools to facilitate the creation of transition to accessible html format
  * [[UpBrowser]], an enhanced browsing context that provides the non-visual browsing of a webpage
  * [[UpEditor]], an online editor for the creation of well structured webpages that can be easily read by UpBrowser. 
  * [[UpStore]], a CMS that allows users to store/share/upscribe documents 
    * This covers all formats from an input pdf/docx/jpeg to the final html/epub3 file
    * UpStore is an entry point to UpEditor, i.e. any imported document can be upscribed in UpEditor and the link between original and upscribed document is maintained.
    * Integrates the sharing and collaborative editing of documents
    * Makes heavy use of tagging of documents for navigation within UpStore
  * [[UpFixer]], a browser extension that allow the enhancement of pre-existing webpages
    * For example, one user can define the rules which will improves the accessibility of lemonde.fr articles so that they can be easily consulted by the UpBrowser

## What it is ? (Previous)
* A collaborative web-tool that facilitates the transformation of printed documents (graphics/pdf) to html format with an option to publish to epub format, the standard for electronic books.
* A web-app that allows 
  * the creation of html documents from scratch
  * the collaborative transcription of existing documents/books to html format with built-in OCR (Optical Character Recognition)
  * the automatic generation of an synchronised audio version
  * the online reading of epub3 documents based on the [Readium](http://readium.github.io/)

##Why ?##
* Why html first ?
  * Because the web is everywhere. Because content can be created/modified directly without having the overhead of the epub3 wrapper
* Why epub3 ?
  * Because [epub3](http://www.idpf.org/epub/30/spec/epub30-overview.html), is the standard for e-books and is compatible with all modern e-book readers, it's the future of electronic publishing, have a look [here](This has to go somewhere) to feel the power
  * epub3 documents allow simple navigation by line, by paragraph, by chapter bringing true accessibility to the print-challenged.
  * Because epub3 allows adding an audio layer (also called a media overlay) so that every epub3 document is instantly available in audio
  * Because
* Why transformation ?
  * Because so much existing material is not accessible for the print-challenged. 
    * By print-challenged we mean those who are unable to read, or have difficulty reading, printed materials, (Low-vision / Learning disabilities e.g. dyslexia / Neuro-motor )
    * Because the world is going digital but there is a risk that so much existing material gets left behind 

* Why a collaborative webtool ? 
  * Crowd-sourcing the transcription of large documents allows them to be upscribed, and shared, quickly.


* Have a look at some [[usecases|Usecases]]
* [[The FAQ|The-FAQ]]

### Accessibility enhancements are
* Font size/color, background color adapted per student
* Text-highlighting as student moves through text
* Text-To-Speech with highlighting
* Enhanced navigation by keyboard (and other enhanced accessibility input devices)

