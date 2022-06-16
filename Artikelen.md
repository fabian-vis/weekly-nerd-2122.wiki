# Cascade Layers

CSS Cascade Layers are intended to solve problems in CSS. Lets say you want to override styles from somewhere else in our code. Normally you'd do it with certion Methodologies or best practices but with Cascade layers you can give the user more direct control over the cascade. This way we can could more intentionally cascading systems.

A Cascade Layer can be created in 3 different ways:

The first way to specify it is by putting the CSS rules for that layer inside a @layer at-rule: 
```css
@layer base { 
  /* some css rules */ 
} 
```
You can also specify it with an import : 
```css
@import(base.css) layer(base); 
```

And finally, you can create a named cascade layer without assigning any styles like this:
```css
@layer base; 
```

Layers can also be grouped with nested layers:

```css
@layer layer-1 {  
  p { color: red; } 
} 
@layer layer-2 {  
  p { color: yellow; } 
} 
@layer layer-3 { 
  @layer sub-layer-1 {  
    p { color: pink; }  
  } 
  @layer sub-layer-2 {  
    p { color: green; }  
  } 
  /* un-nested */ 
  p { color: blue; } 
} 
```

From there, you have the ability to create several layers and arrange them in any way you desire: 
```css
@layer base { 

  a { 
    color: red; /* ignored */ 
  } 

 

  .link { 
    color: blue; /* ignored */ 
  } 
} 


 
@layer typography { 
  a { 
    color: green; /* styles all links */ 
  } 
} 

 

@layer utilities { 
  .orange { 
    color: orange;  /* styles all .orange */ 
  } 
}
```
Let’s say that we have the the following layer stack at the top of your CSS file: 
@layer base, typography, utilities; 

It will make all the links appear green, except the .orange one which will be orange.

_The sad part is: Cascade layers are currently only supported in Firefox most recent version. Chrome edge and safari still do not support cascade layers!_

[Positivethinking.tech](https://positivethinking.tech/insights/css-cascade-layers-explained/)

[CSS-Tricks](https://css-tricks.com/css-cascade-layers/)

# TypeScript

[Kijk deze nerd](https://www.youtube.com/watch?v=d56mG7DezGs)

# Artikel 3