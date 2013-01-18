# Why a markup system ?

When I set up Ishimaru Design a few years ago, I decided from the start to make it bilingual, even thought I began with static pages that were published with Forumotion's HTML module.
Since that, a lot of things have changed, for the site moved to a FTP host one year after, and I started learning PHP. Even today, I'm still learning new things, wether by reading tutorials or by modifying forums and CMS.
When I started using PHP, I didn't use any language file and I was using one SQL table per language, so the files were bigger.  Then I started to move all hardcoded texts to a separate file that I load on top of every page.  On the tables side, I didn't want to multiply tables anymore, and I even didn't want to multiply fields, for it is not flexible enough according to me.

From that came the idea of this markup system in order to store all languages in one field per data.  For this, I had to find characters for which the odds to be used in a given context by a member is very low. So, I chose to use the following characters in order to reach my goal : [] {} | and newline code (\n).
Then I created a functions library in order to crop the part to display according to the language and to convert it into HTML markup for display.

I created this guide in order to show how this system works, even thought it will mostly be used by admins and moderators.

## Short texts (titles, short descriptions, etc.)

For data using one-line text fields. The syntax is quite simple :

```
{fr|Exemple de titre}||{en|Sample title}
```

A few exceptions such as the site description use a multiline field.  In this case, the syntax must be like this :

```
{fr|Description du site}
{en|Site description}
```

## Long texts using (or not) BBCodes

These texts might use newlines, so in this case, a double newline is used as the separator between languages.

```
{fr|Ceci est un exemple de description longue}

{en|This is a sample long description}
```

## Special case : Social links

Located in the general settings, the social links are presented as a list of links that contain info for each of them : Link URL, Image URL and the social network name which will be displayed in the alternate text.

```
[fr|{http://facebook.com/MaPage|styles/facebook.png|Facebook}
{http://twitter.com/MonFil|styles/twitter.png|Twitter}]

[en|{http://facebook.com/MyPage|styles/facebook.png|Facebook}
{http://twitter.com/MyTimeline|styles/twitter.png|Twitter}]
```


## Special case : News forum

As simple as short texts, in order to assign a news forum per language :

```
{fr|100}||{en|101}
```

The number is the forum ID.

## Special case : Footer links (website links and affiliates)

This is the most complex structure, for it contains several link lists, for which a maximum of flexibility to organize them is needed.  The number of newlines become thus extremely important. Three newlines separate languages while two newlines separate lists while one newline separate each link.

```
[fr]{resources.php|Ressources}
{tutorials.php|Tutoriels}
{http://github.com|GitHub}

{http://fluxbb.fr|FluxBB Fr}
{http://validator.w3.org|Validation HTML}


[en]{resources.php|Resources}
{tutorials.php|Tutorials}
{http://github.com|GitHub}

{http://fluxbb.org|FluxBB}
{http://validator.w3.org|HTML validator}
```

So, we get two lists of links for each language, the first list contains three links and the second list contains two links.

# Conclusion

This system seems complex for someone that isn't used to it, but once we get used to its syntax, it becomes quite simple to use, as this system barely reminds Wiki codes and Markdown.