### Foreach
Foreach method performs the given action for each element of the array/slice until all elements have been processed or the action generates an Error.

 * Parameters:
    * FnForeachList - define the function to call the foreach method of the ListType
 * Returns:
    

```go
package main

import (
	"fmt"

	col "github.com/jose78/go-collection/collections"
)

type user struct {
	name string
	age  int
	id   int
}

func main() {
	newList := col.GenerateList(user{"Alvaro", 6, 1}, user{"Sofia", 3, 2})
	newList = append(newList, user{"Mon", 0, 3})

	newList.Foreach(simpleLoop)
	
	if err := newList.Foreach(simpleLoopWithError); err != nil{
		fmt.Printf("This error >>> %v <<< was produced", err )	
	}
}

var simpleLoop col.FnForeachList = func(mapper interface{}, index int) {
	fmt.Printf("%d.- item:%v\n", index, mapper)
}


var simpleLoopWithError col.FnForeachList = func(mapper interface{}, index int) {
	if index > 1{
		panic(fmt.Sprintf("Error produced with index == %d\n", index))
	}
	fmt.Printf("%d.- item:%v\n", index, mapper)
}
```
Result of execution

```bash
$ go run main.go 
0.- item:{Alvaro 6 1}
1.- item:{Sofia 3 2}
2.- item:{Mon 0 3}
0.- item:{Alvaro 6 1}
1.- item:{Sofia 3 2}
Recovered in f Error produced with index == 2

ERROR: Error produced with index == 2
This error >>> Error produced with index == 2
 <<< was produced
```
[Try this example](https://play.golang.org/p/KnXrsRXD2TI)