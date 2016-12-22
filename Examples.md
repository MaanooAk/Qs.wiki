# Examples

```JavaScript
var funcs = {
  store: function (i) { /*...*/ },
  copy: function (i) { /*...*/ },
  go: function (i) { /*...*/ }
}

qaff('[data-click]', function (i) {
  i.onclick = funcs[i.getAttribute('data-click')]
})
```

```JavaScript
qaff('.plant', function (x) {
  var id = x.getAttribute('data-id')

  qs(x, '.image').onclick = (function (_id) {
    return function () { showPlant(_id) }
  }(id))
})
```