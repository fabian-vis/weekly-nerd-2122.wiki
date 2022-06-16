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

TypeScript is a superset of JavaScript, meaning that it contains all of the functionality of JavaScript and adds extra layers on top of it. TypeScript offers the user more control over his code in the form of type annotations, interfaces and classes.

JavaScript is dynamically typed. Therefore, programs written in JavaScript do not know the data type of a variable until that variable is assigned a value at runtime. This can result in bugs that are often overlooked, especially in large applications.

TypeScript, on the other hand, uses static typing. Variables can be given a type when they are declared. TypeScript will check types at compile time, and throw an error if the variable is ever given a value of a different type. However, the error does not prevent the code from executing. The code will still be compiled into plain JavaScript and run normally.

Static typing is optional in TypeScript. Variables can be given the type any, which will allow its values to be any type. If no type is given, the type will be set to any by default.

Below is an example using TypeScript to assign a couple of different data types:

```javascript

let name:string = 'Fabian Vis'; 

let isPresent:boolean = true;

let fruits: string[] = ['Apple', 'Orange', 'Banana'];
```

Now an example with a function:

```javascript

function askForFood(food: string) {
console.log(`May I please have ${food}?`);
}

```

If we call askForFood(11), we will receive this error at compile time: Argument of type ‘11’ is not assignable to parameter of type ‘string’. However, the JavaScript file will still be created, and when ran, the following will log to the console: May I please have 11?

TypeScript will also inform you if a function has been called with an unexpected number of arguments. If we call askForFood(), we will receive the error: Expected 1 arguments, but got 0. When ran, the JavaScript program will still log the following: May I please have undefined?

you can also use interfaces to give types to object properties. We use the interface when creating objects that should have properties matching the ones we described in the interface.

```javascript

interface Student {
  name: string,
  major: string
  graduationYear: number
}
const bestStudent: Student = {
  name: 'Anne Smith',
  major: 'History',
  graduationYear: '2018'    //this is a string
}

```

When compiling the above code, we would see the error: Types of property ‘graduationYear’ are incompatible. Type ‘string’ is not assignable to type ‘number’.


In Visual Studio Code TypeScript will also present the errors to the developers while they are typing the code. Companies all over the world are using TypeScript daily.

So in short: TypeScript helps the user by correcting simple mistakes which makes things much easier and quicker!





# Artikel 3