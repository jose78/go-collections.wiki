### Map
Map function iterates through a MapType, converting each element into a new value using the function as the transformer.

 * Parameters:
    * FnMapperMap - define how you should implement a correct mapper for MapType. There are two ways of execution:
         1. Return a tuple of key, value... This option will generate a Map
         2. Return a simple value... This option will generate a List
 * Returns:
    1. ListType or MaptType with the result of each execution.
    2. If there any kind of error, it will intercepted and returned in this variable.


```go
package main

import (
	"fmt"

	col "github.com/jose78/go-collection/collections"
)

type User struct {
	name string
	id   int
}

func main() {

	container := col.MapType{}
	container[1] = User{"Alvaro", 6}
	container[2] = User{"Sofia", 3}
	container[3] = User{"empty", 0}

	resultsList, err := container.Map(mapperToGenerateList)
	if err != nil {
		fmt.Printf("Error %v", err)
	}
	fmt.Println(resultsList)

	_, err = container.Map(mapperUserWithFails)
	if err != nil {
		fmt.Printf("----- > Error %v\n", err)
	}

	resultsMap, err := container.Map(mapperToGenerateMap)
	if err != nil {
		fmt.Printf("Error %v", err)
	}
	fmt.Println(resultsMap)

}

var mapperToGenerateList col.FnMapperMap = func(keyMapper, valueMapper interface{}, index int) (key, value interface{}) {
	user1Item := valueMapper.(User)
	value = user1Item.name
	return
}

var mapperToGenerateMap col.FnMapperMap = func(keyMapper, valueMapper interface{}, index int) (key, value interface{}) {
	value = valueMapper.(User).name
	key = valueMapper.(User).id
	return
}

var mapperUserWithFails col.FnMapperMap = func(keyMapper, valueMapper interface{}, index int) (key, value interface{}) {
	panic(fmt.Errorf("**** This is a Dummy fail -> %v", valueMapper))
}
```
Result of execution

```bash
$ go run main.go [Alvaro Sofia empty]
----- > Error **** This is a Dummy fail -> {Alvaro 6}
map[0:empty 3:Sofia 6:Alvaro]

```
[Try this example](https://play.golang.org/p/d5Df4Req11c)