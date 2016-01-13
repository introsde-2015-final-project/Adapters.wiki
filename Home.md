## Adapter Endpoints

**GET /adapter/getPictureUrl**
<br/>https://blooming-taiga-5051.herokuapp.com/adapter/getPictureUrl
* **Description** <br/>_It returns some information about a random picture taken from Instagram. The picture has a random tag between: "happiness", "happy", "smile", "motivation" and "nevergiveup"._
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "low_resolution_url": "https://scontent.cdninstagram.com/hphotos-xtp1/t51.2885-15/s320x320/e35/12547152_1653848551530735_1161613496_n.jpg",
  "standard_resolution_url": "https://scontent.cdninstagram.com/hphotos-xtp1/t51.2885-15/s640x640/sh0.08/e35/12547152_1653848551530735_1161613496_n.jpg",
  "link_instagram": "https://www.instagram.com/p/BAeTjPQJEr9/",
  "random_tag": "happiness"
}
```

<br/>
<br/>
**GET /adapter/getQuote**
<br/>https://blooming-taiga-5051.herokuapp.com/adapter/getQuote
* **Description** <br/>_It returns a motivational phrase taken from "Quotedesign" API_
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
"id":259,
"author":"Daniel Mall",
"permalink":"http://quotesondesign.com/?p=259",
"quote":"Technology over technique produces emotionless design.  "
}
```