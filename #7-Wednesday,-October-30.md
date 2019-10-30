## What have I done today?

I've been trying to fix that objects without a description would also be shown.
Within the App I couldn't figure it out, so I tried it in the console.
I wrote many different codes and finally I found one that could loop through the objects and check for description.

**Array**
```
let data = [
{
		description: {
    	value: 'descriptionValue 1'
    },
		title: {
			value: 'titleValue1'
		}
},
{
		description: {
    	value: 'descriptionValue 2'
    },
		title: {
			value: 'titleValue2'
		}
},
{
		description: {
    	value: 'descriptionValue 2'
    },
		title: {
			value: 'titleValue3'
		}
}
]
```
**Functie**
```
let testF = (object) => { console.log(object.description.value) }
```

**Looping through data**
```
( loopData => {
	data.forEach(testF)
}

)()
```

When I tried this in my App, it didn't work.
I think it's because that it asked for the data before it was defined.
So I did some research and found out about callback functions.
I will continue learning about callback functions and try it again.