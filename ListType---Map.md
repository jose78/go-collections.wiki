### Map
Map function iterates through a ListType, converting each element into a new value using the function as the transformer.

 * Parameters:
    * FnMapperList - define how you should implement a correct mapper for Listype
 * Returns:
    1. ListType with the result of each execution.
    2. If there any kind of error, it will intercepted and returned in this variable.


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
	results, err := newList.Map(mapperLst)
	if err != nil {
		fmt.Printf("Error %v", err)
	}
	fmt.Println(results)
}

var mapperLst col.FnMapperList = func(mapper interface{}, index int) interface{} {
	user1Item := mapper.(user)
	return user1Item.name
}

```
Result of execution

```bash
$ go run main.go 
[Alvaro Sofia]
```
[Try this example](https://play.golang.org/p/kOca63MsrIc)