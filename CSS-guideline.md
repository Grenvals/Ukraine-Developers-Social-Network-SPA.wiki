# CSS guideline

[![Review](images/logo.png)](images/logo.png)
[![Review](images/logo.png)](images/logo.png)

  <p align=center>ffffffffff <p>

[Review](images/css-guideline/image-1.png)

```javascript
// погано
class Jedi {
  constructor() {}

  getName() {
    return this.name;
  }
}

// погано
class Rey extends Jedi {
  constructor(...args) {
    super(...args);
  }
}

// добре
class Rey extends Jedi {
  constructor(...args) {
    super(...args);
    this.name = "Rey";
  }
}
```

```sass
//Style for layout as seen from the entire page

.l-header
  position: fixed
  top: 0
  left: 0
  z-index: 100
  width: 100%

//Style of the header part
.p-header
  display: flex
  &__logo
    width:100px
    height:50px
```
