Fari is available in multiple languages like English, Spanish and French but if you are interested in translating Fari in another language or update a bad translation, this document is the right place to start.

Fari's supported languages are split into multiple files where each file contains a list of keys used by the app and their translated values. 

# Adding a new language to Fari

To add a new language to Fari, you can download the [english translation file](https://github.com/fariapp/fari/blob/master/lib/services/internationalization/locales/enTranslation.ts) and update the values of each key. 

Once the file is translated, [open a feature request](https://github.com/fariapp/fari/issues/new/choose) and upload the new file in the issue. 

A developer will then integrate the file into the application.

# Updating a translation value

It's possible that something in the app was badly translated, in that case, you can find the proper [language file](https://github.com/fariapp/fari/tree/master/lib/services/internationalization/locales) and open an issue to say which key needs to be updated and what should be the new value. 

Also, try to include the reason why the original value was not good.

# About Page

The About page is not translated using the translations keys like the rest of the pages, it instead uses one markdown file per language which is saved in [this folder](https://github.com/fariapp/fari/tree/master/lib/routes/About/page). 

If you want to translate the app, you should also provide a translated version of the About page in markdown format. 

To do so, you can [download the English About page](https://raw.githubusercontent.com/fariapp/fari/master/lib/routes/About/page/About.en.md) and translate its content in the language of your choice.