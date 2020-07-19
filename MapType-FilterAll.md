### FilterAll
FilterAll method finds all ocurrences in a collection that matches with the function criteria.

 * Parameters:
    * FnFilterMap- this type define the structure the function to implement if you want to filter the Map
 * Returns:
    1. MapType with all elements matched.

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
	newMap := generateMapTest()	
	result := newMap.FilterAll(filterEmptyName)
	fmt.Printf("Result: %v", result )	
}

func filterEmptyName(key interface{}, value interface{}) bool {
	user := value.(user)
	return user.name != "empty"
}

func generateMapTest() (container col.MapType) {
	container = col.MapType{}
	container[1] = user{"Alvaro", 6,1}
	container[2] = user{"Sofia", 3,2}
	container[3] = user{"empty", 0,-1}
	return container
}
```
Result of execution

```bash
$ go run main.go 
Result: map[1:{Alvaro 6 1} 2:{Sofia 3 2}]
```
[Try this example](https://play.golang.org/p/dHL3q6a2eY3)