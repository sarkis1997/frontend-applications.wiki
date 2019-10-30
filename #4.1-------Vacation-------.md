#What have I done?

### Finally found the problem
I was trying to console.log my variable outside the fetch function.
I had stored my json data in a variable. All the time I was trying to log the variable with it's assigned array, but it was giving me a empty array back. After a few days of frustration and attempting writing better code, I finally had found the problem.
I had to set a delay with setTimeOut before I had to console.log the variable. It appeared that the function needed time to run and fetch the data.