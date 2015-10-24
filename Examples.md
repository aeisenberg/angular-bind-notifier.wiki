# Example usage

This page is here to serve as a reference of (some of) the different ways you can use the `bind-notifier` directive.

> PR's accepted to add more. 

### Rendering text
```html
<div bind-notifier="{ ns: expr }">
  {{:ns:text}}
</div>
```

---

### Rendering text (with `ng-bind`)
```html
<div bind-notifier="{ ns: expr }" ng-bind=":ns:text">
```

---

### Setting classes
```html
<div bind-notifier="{ ns: expr }" class="{{:ns:'some-class', someExpr}}">
```

---

### Setting classes (with `ng-class`)
```html
<div bind-notifier="{ ns: expr }" ng-class=":ns:{ x: x, y: y }">
```

---

### Setting style(s)
```html
<div bind-notifier="{ ns: expr }" style="{{:ns:readOnly}}">
```

---

### Setting style(s) (with `ng-style`)
```html
<div bind-notifier="{ ns: expr }" ng-style=":ns:styleObject">
```

---

### `ng-show`
```html
<div bind-notifier="{ ns: expr }" ng-show=":ns:showPredicate">
```

---

### `ng-hide`
```html
<div bind-notifier="{ ns: expr }" ng-hide=":ns:hidePredicate">
```

---

### `ng-if`
```html
<div bind-notifier="{ ns: expr }" ng-if=":ns:ifPredicate">
```

---

### `ng-repeat`
```html
<div bind-notifier="{ ns: expr }" ng-repeat="item in :ns:collection">
  <span>{{::item}}</span>
</div>
```

---

### `ng-repeat` (with collection length notifier)
```html
<div bind-notifier="{ ns: collection.length }" ng-repeat="item in :ns:collection">
  <span>{{::item}}</span>
</div>
```