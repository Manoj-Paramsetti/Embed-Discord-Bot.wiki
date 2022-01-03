### Text
**Heading 1:**
```xml
!embed
<h1>Your Heading<desc>Description<h1>
```
Output:

<img src="https://imgur.com/5yQTxgs.png">
<br>
<em>This message is sent by me. So, it shows my name and profile</em>
<be>

**Heading 2:**
```xml
!embed
<h2>Your Heading<desc>Description<h2>
```
Output:

<img src="https://imgur.com/1nPZJoM.png">

**Inline:**
```xml
!embed
<inline>Your Heading<desc>Description<inline>
<inline>Your Heading<desc>Description<inline>
```
Output:

<img src="https://imgur.com/fHd9cMA.png">

**Footer:**
```xml
!embed
<footer>This is footer<footer>
```
Output:

<img src="https://imgur.com/3sEJO4f.png">

### Images
In images, you can use PNG, JPG, JPEG, and GIF
<br>
<br>

**Thumbnail:**
```xml
!embed
<thumbnail>https://media.giphy.com/media/krkrHAEodHgzP72rTI/giphy.gif<thumbnail>
```

Output:

<img src="https://imgur.com/SGoWZ8R.png">


**Large Size Image:**
```xml
!embed
<img>https://media.giphy.com/media/krkrHAEodHgzP72rTI/giphy.gif<img>
```

Output:

<img src="https://imgur.com/BFHRXyI.png">


**Footer with IMG:**
```xml
!embed
<footerImg>This is footer<img>https://i.pinimg.com/originals/88a5ef.png<footerImg>
```

Output:

<img src="https://imgur.com/ZKiDzHu.png">

--- 

## Note
All the syntax will work fine, if we use all in one embed but using both footer and footerImg will not work.
Use enter to make another syntax.
- No two syntax can be used in one line
- No two lines can be used for one syntax 

**Example to use all syntax in one message**
```xml
!embed-teal
<h1>Hello everyone<desc>Some description<h1>
<h2>Hello everyone<desc>Some description<h2>
<inline>Inline Heading<desc>Some description<inline>
<inline>Inline Heading<desc>Some description<inline>
<inline>Inline Heading<desc>Some description<inline>
<thumbnail>https://ssl-images-amazon.com/images/I/710.jpg<thumbnail>
<img>https://media.giphy.com/media/krkrHAEodHgzP72rTI/giphy.gif<img>
<footerImg>Now! you're reading the footer <img>https://dreamstime.com/b/design-05.jpg<footerImg>

```
<img src="https://imgur.com/FGu6WXD.png">

[License](https://github.com/Manoj-Paramsetti/Embed-Discord-Bot/blob/main/LICENSE) &nbsp;&nbsp;&nbsp;&nbsp; 
[Portfolio](http://manoj-paramsetti.github.io/)&nbsp;&nbsp;&nbsp;&nbsp; 
[Wiki](https://github.com/Manoj-Paramsetti/Embed-Discord-Bot/wiki)&nbsp;&nbsp;&nbsp;&nbsp;
[Pull Request](https://github.com/Manoj-Paramsetti/Embed-Discord-Bot/pulls)&nbsp;&nbsp;&nbsp;&nbsp;
[Issues](https://github.com/Manoj-Paramsetti/Embed-Discord-Bot/issues)
