[![Review](images/logo.png)](images/logo.png)

<h1 align=center>CSS guideline<h1>

## Review
  - FLOCSS
    - [Basic concept](#Basic-concept)
    - [File structure](#File-structure)

## FLOCSS 

  ### 🌎 Basic concept 

   **Foundation Layout Object CSS** - 
   CSS design concept that takes advantage of OOCSS, BEM, and SMACSS.
   CSS design concept often used in Japan devised by [Hiroki tani](https://twitter.com/hiloki) CSS organization methodology. 
   - FLOCSS documentation - [Github](https://www.google.com/url?q=https://github.com/hiloki/flocss/blob/master/README_eng.md&sa=D&source=editors&ust=1615109897808000&usg=AOvVaw0qXRZEpJyEK9JAdo1OLadO) 
   - Introduction to FLOCSS - [Youtube](https://www.youtube.com/watch?v=5xm8bOTr8LI)

  ### 📂 File structure

```
style
   └── foundation                /* Manages the default style of the entire site
   |     ├── _reset.sass
   |     ├── _base.sass
   |     ├── _variable.sass      /* Variables that can be used throughout the site
   |     └── _mixins.sass        /* Manages mixns that can be used throughout the site
   └── layout                    /* Manages areas that make up each page and common to the entire site
   |     ├── _base.sass
   |     ├── _variable.sass   
   |     └── _mixins.sass    
   └── object                    /* Manages modules with reusable throughout the entire site patterns
         ├── component           /* Manages small units of modules (buttons, etc.)
         |     ├── button.sass
         |     ├── card.sass
         |     ... 
         ├── project             /* Manages a big unit module composed of several ↑ components and other elements
         |     ├── _card.sass
         |     ├── _profile.sass 
               ...   
         ├── utility             /* Manages styles that cannot be solved by Component and Project modifiers (patterns) and useful classes for adjustment.
         |     ├── _utility.sass
         |     ├── _color.sass 
         |     ├── _margin.sass 
         |     └── _padding.sass     
         └── theme               /* Color switching by theme, different colors for page units 
               ├── _blue.sass
               ...
   
```
 

 