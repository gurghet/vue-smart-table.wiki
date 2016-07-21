To filter you must send an event with an object as a message.

The object must contain a `filter` and a `col`. The `filter` will contain the condition for excluding some rows, the `col` will restrict the scope of the filter to the specified fields.

In filter you can put a string or a function. If you put a string, the filtering will be a straightforward comparison with the string. If you put a function it must be return another function. The inner function will accept the value of the current row and will return a boolean: `true` for visible, `false` for filtered.

For example if you want to filter for the word "red" you will write:

    this.$broadcast('filter', {filter: function () {
      return function (rowValue) {
        return rowValue === 'red'
      }
    }})

Normally you want to filter for some dynamic value, for example for a value entered by the used in an input form, in this case just pass the filter term as an argument to the outer function and close over it.

    this.$broadcast('filter', {filter: function (term) {
      return function (rowValue) {
        return rowValue === term
      }
    }})

The default action for a filter is to append the classes `smart-filter custom-filter` to 