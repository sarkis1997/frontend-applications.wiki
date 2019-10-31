## What have I done today?

I've achieved to filter all the HTML elements out of the description.
I did this with Regex.
It's just a short line of code but very efficient:
```
export let filterHTML = (obj) => {
    // replace alles tussen < html tags > en &nbsp;
    obj.description.value = obj.description.value.replace(/(<([^>]+)>)|&nbsp;/g, ' ');
}
```
But the thing is that it just filters the first object. To filter all the objects, I had to loop through the whole array.
I did that with a 'forEach' function, which I give the Regex as parameter.
```
(fetchData => {
    fetchString
    .then(res => res.json())
    .then(json => {
        dataRaw = json.results.bindings
        loopData()
        dataRaw.forEach(filterHTML)
    })
})()
```

Also another big struggle I had was to to show all the objects, even without a description. I had already figured out that I had to use a callback or promise for this. With underneath code I fetch the data, parse it to JSON and thereafter I callback the 'loopData' function:
```
t loopData = () => {
    dataRaw.forEach(checkDescription)
            console.log(dataRaw)
}

let checkDescription = (obj) => {
    if (!obj.description) {
        obj.description = {
            value: "Excuses, voor dit object is er nog geen beschrijving beschikbaar"
        }
        console.log('geen description')
    } else {
        console.log('wel description')
        return
    }
}
```
The loopdata function will check if the objects do have a description property. If they don't it will assign the description as a property. This way I've figured out how to display all the objects even without a description.

Further I have deployed my App with Netlify, which was very easy. The only thing I am still trying to figure out, is how to push new written code to the deployed App. Because for now changes don't affect on the Netlify server.