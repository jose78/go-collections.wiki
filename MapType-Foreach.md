### Foreach
Foreach method performs the given action for each element of the map until all elements have been processed or the action generates an Error.

 * Parameters:
    * FnForeachMap - define the function to call the foreach method of the MapType
 * Returns:
    

```go
package main

import (
	"fmt"

	col "github.com/jose78/go-collection/collections"
)

type User struct {
	name string
	age  int
}

func main() {

	container := col.MapType{}
	container[1] = User{"Alvaro", 6}
	container[2] = User{"Sofia", 3}
	container[3] = User{"empty", 0}
	
	container.Foreach(simpleLoop)
	
	if err := container.Foreach(simpleLoopWithError); err != nil{
		fmt.Printf("This error >>> %v <<< was produced", err )	
	}
}

var simpleLoop col.FnForeachMap = func(keyMapper,valueMapper interface{}, index int) {
	fmt.Printf("%d.- %v:%v\n", index, keyMapper,valueMapper)
}


var simpleLoopWithError col.FnForeachMap = func(keyMapper,valueMapper interface{}, index int) {
	if index > 1{
		panic(fmt.Sprintf("Error produced with index == %d\n", index))
	}
	fmt.Printf("**** %d.- %v:%v\n", index, keyMapper,valueMapper)
}

```
Result of execution

```bash
$ go run main.go 0.- 1:{Alvaro 6}
1.- 2:{Sofia 3}
2.- 3:{empty 0}
**** 0.- 1:{Alvaro 6}
**** 1.- 2:{Sofia 3}
This error >>> Error produced with index == 2
 <<< was produced
```
[Try this example](https://play.golang.org/p/qt07_ffhSye)