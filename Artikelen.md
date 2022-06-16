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

# Optimization of images

From not only own experiences but also from the weekly nerd with Vitaly Friedman I learned that Images can really reduce a website's load time. Load times are vital because no one wants to wait 20 seconds before a website is loaded, most people actually lose interest when a page takes longer then 10 seconds to load.So I decided to take a look at how to improve a image in a way that it positively increases the loading time of a website.

The most important thing to remember is the more Kb or MB your image is the longer it takes to load. With that in mind lets take a look at how to decrease an image size.

### JPEG XL

The JPEG XL has an and is particularly optimized for responsive web environments, so that content renders well on a wide range of devices. Moreover, it includes several features that help transition from the legacy JPEG format.
Migrating to JPEG XL reduces storage costs because servers can store a single JPEG XL file to serve both JPEG and JPEG XL clients. Existing JPEG files can be losslessly transcoded to JPEG XL, significantly reducing their size. These can be restored into the exact same JPEG file, ensuring backward compatibility with existing JPEG-based applications. This provides a smooth transition from legacy JPEG platforms to the modern JPEG XL.

<img width="678" alt="Schermafbeelding 2022-06-16 om 17 30 25" src="https://user-images.githubusercontent.com/70572501/174106075-0f15f826-cb77-4a51-a89f-1875b09c5760.png">

[jpeg.org](https://jpeg.org/jpegxl/)

### AVIF

An AVIF image offers significant file size reduction compared with JPEG, PNG and WebP and is currently supported on Google Chrome, Firefox and Android. 

AVIF is the still picture format created from an extraction of the keyframes of the video format AV1 which is developed by [Alliance for Open Media (AOMedia)](https://aomedia.org/) in collaboration with Google, Cisco and Xiph.org. This new technology is getting a lot of praise with [Netflix already claiming](https://netflixtechblog.com/avif-for-next-generation-image-coding-b1d75675fe4) the AVIF image format to be far superior to the JPEG, PNG and even the newer WebP image formats for it’s image quality to compressed file size ratio. With the JPEG having been around for decades it is certainly time for a new advanced alternative, making the AVIF a really exciting development with  the potential to be widely adopted.

The AVIF image format offers significant file size reduction for lossy images compared with JPEG and even WebP. A lossy image is when unnecessary data from the original image file is removed to reduce the data size, this process however is irreversible. On average there is a 50% saving by using an AVIF image compared to a JPEG and 20% savings compared to WebP images.

![image](https://user-images.githubusercontent.com/70572501/174107302-f1d4c02e-5c37-4bd4-9c49-997d8a7e2160.png)

Sadly though, AVIF is currently only supported for Chrome and Firefox. So you have to use something different on IOS devices and safari MacOS users.

[Finally.agency](https://www.finally.agency/blog/what-is-avif-image-format)

### WebP

WebP is a modern image format that provides superior lossless and lossy compression for images on the web. Using WebP, webmasters and web developers can create smaller, richer images that make the web faster.

WebP lossless images are [26% smaller](https://developers.google.com/speed/webp/docs/webp_lossless_alpha_study#results) in size compared to PNGs. WebP lossy images are [25-34% smaller](https://developers.google.com/speed/webp/docs/webp_study) than comparable JPEG images at equivalent [SSIM](https://en.wikipedia.org/wiki/Structural_similarity) quality index.

WebP is supported in Google Chrome, Safari, Firefox, Edge and even the Opera browser!

[developers.google.com](https://developers.google.com/speed/webp)

### Photoshop

Another way to reduce the image file size is by using the Save for Web command in Photoshop. When using this command, you want to adjust the image to the lowest file size possible while keeping an eye on image quality. This does require you to have Adobe Photoshop though.

![image](https://user-images.githubusercontent.com/70572501/174109459-b1de28d2-d751-4368-a2bc-c05dd6675c80.png)

[Shopify](https://www.shopify.com/blog/7412852-10-must-know-image-optimization-tips)


### Conclusion

These are just a couple of ways to reduce the image size of your image. There are also other ways to make your images score better in SEO which in turn also makes you score better in google but that is a whole different topic!
