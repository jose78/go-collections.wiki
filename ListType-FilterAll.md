### FilterAll
FilterAll method finds all ocurrences in a collection that matches with the function criteria.

 * Parameters:
    * FnFilterList - this type define the structure the function to implement if you want to filter the List
 * Returns:
    1. ListType with all elements matched.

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
	result := newList.FilterAll(filterChildren)
	fmt.Printf("Result: %v", result )	
}

var filterChildren col.FnFilterList = func(item interface{}) bool {
	user := item.(user)
	return user.name != "Mon"	
}
```
Result of execution

```bash
$ go run main.go 
[{Alvaro 6 1} {Sofia 3 2}]
```
[Try this example](https://play.golang.org/p/NjT0BBG3Hy2)