# Svelte

## What is Svelte?
> Svelte is a radical new approach to building user interfaces. Whereas traditional frameworks like React and Vue > do the bulk of their work in the browser, Svelte shifts that work into a compile step that happens when you build your app.
>
> Instead of using techniques like virtual DOM diffing, Svelte writes code that surgically updates the DOM when > the state of your app changes.

Quoted from [Svelte.dev](https://svelte.dev/)

## Advantages
* Lightweight
* Fast
* Simplicity
* No virtual DOM
* Scoped style
* Compiler (Everything code becomes HTML/CSS/JS)

## Disadvantages
* Editor integration
* Limited 3rd party modules
* No standard structure
* Minimal documentation
* Small community

## My Experience
I didn't have much experience with frameworks. The only framework I worked with once was React. Because of the lack on support for Svelte I learned to write better JS, because I had to learn the basics (vanille JS) better.
All the frameworks are based on vanille JS, so I knew that better knowledge of vanille JS would help me write JS in a framework.

Svelte claims that it is faster than React, because it updates the DOM surgically. Well That is true, because it 'surgically' update the DOM. React has to go through the whole DOM and compare that to the virtual DOM to see the changes and update. Well I was thinking, React is build of components and each component does have it's own virtual DOM. A component is part of a larger component, which means that components do have a small DOM. That means that It wouldn't take very long to compare the actual DOM with the virtual DOM, which doesn't have a big effect on the speed of the app. So in theory Svelte is faster, but I think that it hardly has any difference in practice. 