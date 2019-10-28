### What have I done today?

Today I've got bootstrap working. 
I was struggling with configuring it with rollup-config.js, because I tried to implement a scss compiler.
Normally I don't use/like scss, but I thought that it was necessary to get Bootstrap working. 
After a different kind of configures and looking at some examples of configured apps, I've improved my knowledge about how Rollup works. 
I also found out that Bootstrap needs jQuery and that I hadn't imported it in my app.
So after importing jQuery it still didn't work, it must be something else.
I was thinking of why do I need Sass... Well it seemed like it wasn't needed.
I imported the Bootstrap stylesheet with the underneath code in the App.svelte (top-level component).

```<svelte:head>
  <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css">
</svelte:head>
```

Bootstrap was working. 
While doing research, I did also found out that Svelte had it's own variant of Bootstrap called Sveltestrap.
This is just simplified Bootstrap I guess. 
With Bootstrap you do create elements and give it classes, but with Sveltestrap you can import the elements directly from sveltestrap.
`import { Col, Row } from 'sveltestrap'`
and use it like
`<Col></Col>`

***

Further I have made a template for the items which I fetch.
I've succeed to pass the props with it.
I did this to make the code and structure more clear. 

***

At the moment I am struggling with filtering HTML tags from the fetched descriptions.
Underneath code does work in the browser, but it doesn't for my fetched data.
```
let dataTest = [
	{ description: {
			value: "test"
		} 
	},
	{ description: {
			value: "<P>test2</P>"
		} 
	}
]

let filterHTMLTest = (obj) => {
    obj.description.value = obj.description.value.replace(/test/g, 'nieuweTEXT');
}

dataTest.forEach(filterHTMLTest)

console.log(dataTest)
```