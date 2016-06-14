1 - Open [codepen.io](http://codepen.io/gurghet/pen/PzNvWQ)

2 - HTML:
``` HTML5
<smart-table 
            :body="body" 
            :order-by="['name']"
            >
</smart-table>
```
3 - Javascript
``` javascript
new Vue({
  el: 'body',
  data: {
    body: [
      {name: 'Bob'},
      {name: 'Alice'}
    ]
  }
})
```
4 - ???

5 - [Profit!](http://codepen.io/gurghet/pen/aZNMMj)

![](http://s32.postimg.org/ner6grlg5/2016_06_14_20_45_55.png)