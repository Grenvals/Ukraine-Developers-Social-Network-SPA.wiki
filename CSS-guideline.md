[![Review](images/logo.png)](images/logo.png)

<h1 align=center>CSS guideline<h1>

## Review
  - [FLOCSS](#FLOCSS)
    - [Basic concept](#Basic-concept)
## FLOCSS 

  ### Basic concept 

   **Foundation Layout Object CSS** - 
   CSS design concept that takes advantage of OOCSS, BEM, and SMACSS.
   CSS design concept often used in Japan devised by Hiroki tani(@hiloki
   hiloki/flocss : CSS organization methodology. 
   - [Documentation FLOCSS](https://www.google.com/url?q=https://github.com/hiloki/flocss/blob/master/README_eng.md&sa=D&source=editors&ust=1615109897808000&usg=AOvVaw0qXRZEpJyEK9JAdo1OLadO) 
   - [Introduction to FLOCSS(Video)]()


 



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
