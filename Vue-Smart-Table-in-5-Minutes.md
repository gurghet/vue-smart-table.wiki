Let's say you want to consume `http://api.randomuser.me/?page=1&results=1&seed=a`:

``` json
{
   "results":[
      {
         "gender":"female",
         "name":{
            "title":"ms",
            "first":"jessika",
            "last":"philipp"
         },
         "location":{
            "street":"1906 dorfstraße",
            "city":"trier-saarburg",
            "state":"saarland",
            "postcode":52988
         },
         "email":"jessika.philipp@example.com",
         "login":{
            "username":"beautifulrabbit752",
            "password":"beverly",
            "salt":"rAnOlAB7",
            "md5":"7f0c745a9ed08d8ce145591290f21679",
            "sha1":"8db2b608477177cb2c372dc48e7b9d428572b4a3",
            "sha256":"785ca276f2820a897a1fddb5b9694c2bf1d682fb1abf0f1974fff651159e4738"
         },
         "registered":1203525367,
         "dob":262900128,
         "phone":"0825-7865387",
         "cell":"0170-1578325",
         "id":{
            "name":"",
            "value":null
         },
         "picture":{
            "large":"https://randomuser.me/api/portraits/women/14.jpg",
            "medium":"https://randomuser.me/api/portraits/med/women/14.jpg",
            "thumbnail":"https://randomuser.me/api/portraits/thumb/women/14.jpg"
         },
         "nat":"DE"
      }
   ],
   "info":{
      "seed":"a",
      "results":1,
      "page":1,
      "version":"1.0"
   }
}
```

First, you'd like two things, for Smart Table to gather the data from that endpoint (`endpoint`) and to do it on start (`auto-load`), you'd write:

```html
<smart-table :auto-load="true" endpoint="http://api.randomuser.me/?page=1&results=20"></smart-table>
```

If you do this, you'll get an empty page because Smart Table by default looks for the json path `body` which is not present in our json. Instead we have the property `results`. Let's modify our code:

```html
<smart-table :auto-load="true" endpoint="http://api.randomuser.me/?page=1&results=20" body-field="results">
</smart-table>
```

After that we get this:

![](http://s33.postimg.org/f906v6zwv/2016_06_12_19_44_37.png)

Way too many columns, and some are not even displaying. Let's say we only want the name and a picture.

We need to edit the `header` prop to this:

```html
<smart-table
  :auto-load="true"
  endpoint="http://api.randomuser.me/?page=1&results=20"
  body-field="results"
  :header="{'name.first': 'Name', 'picture.thumbnail': 'Avatar'}"
></smart-table>
```

![](http://s33.postimg.org/vgy6kbgpb/2016_06_12_19_53_54.png)

We can use the dot notation to navigate the data and print the right columns. Also, we would like the picture to render directly in the page, not a lousy link.

We need to write a component to do that. Don't worry it will take a minute.

Every component is just a vue component, it will be rendered inside each cell of a particular column. Smart Table will populate its `value` property with the actual cell data. We will call this component `src2img`:

``` javascript
Vue.component('src2img', {
  template: '<img :src="value"></img>',
  data () {
    return { value: '' }
  }
})
```

This will register the component globally, as you can see, it simply pass whatever value you give it to a `<img>` tag, really nothing fancy but it works!

To add it to our Smart Table we will just tell what in which column it should appear:

``` html
<smart-table
  :auto-load="true"
  endpoint="http://api.randomuser.me/?page=1&results=20"
  body-field="results"
  :header="{'name.first': 'Name', 'picture.thumbnail': 'Avatar'}"
>
  <src2img slot="picture.thumbnail"></src2img>
</smart-table>
```

![](http://s33.postimg.org/ur6mcb5u7/2016_06_12_20_01_37.png)

And that is really it.

## Bonus part!

If you want to order by name, you will have to tell this explicitly to the table:

``` html
<smart-table
  :auto-load="true"
  endpoint="http://api.randomuser.me/?page=1&results=20"
  body-field="results"
  :header="{'name.first': 'Name', 'picture.thumbnail': 'Avatar'}"
  :order-by="['name.first']"
>
  <src2img slot="picture.thumbnail"></src2img>
</smart-table>
```

Clicking on the column title will order the table.