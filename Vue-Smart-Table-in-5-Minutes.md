Let's say you want to consume a complicated json [`http://api.randomuser.me/?page=1&results=20&seed=a`](http://www.jsoneditoronline.org/?id=c52f350c10290b730a49e0187d3282fd) but you don't have much time.

First, you'd like two things, for Smart Table to gather the data from that endpoint (`endpoint`) and to do it on start (`auto-load`), you'd write:

```html
<smart-table
  :auto-load="true"
  endpoint="http://api.randomuser.me/?page=1&results=20"></smart-table>
```

If you do this, you'll get an empty page because Smart Table by default looks for the json path `body` which is not present in our json. Instead we have the property `results`. Let's modify our code:

```html
<smart-table
  :auto-load="true"
  endpoint="http://api.randomuser.me/?page=1&results=20"
  body-path="results">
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
  body-path="results"
  :header="[{key: 'name.first', label: 'Name'}, {key: 'picture.thumbnail', label: 'Avatar'}]"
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
  body-path="results"
  :header="[{key: 'name.first', label: 'Name'}, {key: 'picture.thumbnail', label: 'Avatar'}]"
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
  body-path="results"
  :header="[{key: 'name.first', label: 'Name'}, {key: 'picture.thumbnail', label: 'Avatar'}]"
  :order-by="['name.first']"
>
  <src2img slot="picture.thumbnail"></src2img>
</smart-table>
```

Clicking on the column title will order the table.