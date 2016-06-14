> This tutorial builds upon the previous [10 seconds tutorial](https://github.com/gurghet/vue-smart-table/wiki/Introduction-in-10-seconds).

1 - Write an empty component `<genderize>`
``` javascript
Vue.component('genderize', {})
```

2 - Write the template
``` javascript
template: '<p>{{gender}}</p>'
```

3 - Write a watcher for the `value` passed to the component
``` javascript
watch: { 'value' (v) {
 this.$http.get(
   'https://api.genderize.io/?name='+v.name
 ).then(r => this.$set('gender', r.data.gender))
} }
```

4 - **Done!** You just wrote a component that will tell the gender of our rows!
``` javascript
Vue.component('genderize', {
  template: '<p>{{gender}}</p>',
  watch: { 'value' (v) {
      this.$http.get(
        'https://api.genderize.io/?name='+v.name
      ).then(r => this.$set('gender', r.data.gender))
  } }
})
```

We can add this component to our previous smart table like this:

``` HTML
<smart-table 
            :body="[{name: 'Bob'},{name: 'Alice'}]" 
            :order-by="['name']"
            :header="{name:'name', 'name+': 'gender'}"
            >
  <genderize slot="name+"></genderize>
</smart-table>
```
![](http://s31.postimg.org/hnrq0nwvv/2016_06_14_22_02_07.png)
[DEMO](http://codepen.io/gurghet/pen/vKGwVd)

### Explanation

> The column `name+` is a derived column, it will simply duplicate the name column in this case but it will wrap it in an object, that's why in the component we write `v.name` to read the name instead of just `v`.
> Then we ask a genderize.io to provide a gender, it will return a json with the `gender` property that we pass to the view.