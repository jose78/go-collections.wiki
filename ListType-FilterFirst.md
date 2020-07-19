### FilterFirst
FilterFirst method finds the first ocurrence in a collection that matches with the function criteria.

 * Parameters:
    * FnFilterList - this type define the structure the function to implement if you want to filter the List
 * Returns:
    1. Element matched, if there aren't any ocurrence the value will be nil.
    2. Int value that represent the possition of this element, if there aren't any ocurrence the value will be -1.
    3. If any error is produced it will be stored here.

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
	newList = append(newList, user{"empty", 0, 3})
	newList = append(newList, user{"empty", 0, 3})
	newList = append(newList, user{"empty", 0, 3})
	result,index, err := newList.FilterFirst(filterChildren)
	if err != nil{
		fmt.Println("Error!!!")
	}
	fmt.Printf("Result: %v in %dº possition", result, index )	
}

var filterChildren col.FnFilterList = func(item interface{}) bool {
	user := item.(user)
	return user.name == "empty"	
}
```
Result of execution

```bash
$ go run main.go 
Result: {empty 0 3} in 2º possition
```
[Try this example](https://play.golang.org/p/5KyQ1ODpcw__3)