### Map
Map function iterates through a ListType, converting each element into a new value using the function as the transformer.

 * Parameters:
    * FnMapperList - define how you should implement a correct mapper for Listype. There are two ways of execution:
         1. Return a tuple of key, value... This opstion will generate a Map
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

type user struct {
	name string
	age  int
	id   int
}

func main() {

	var listUsers []interface{}
	listUsers = append(listUsers, user{"Alvaro", 6, 1})
	listUsers = append(listUsers, user{"Sofia", 3, 2})

	newList := col.ParseList(listUsers...)
	resultsList, err := newList.Map(mapperToGenerateList)
	if err != nil {
		fmt.Printf("Error %v", err)
	}
	fmt.Println(resultsList)

	_, err = newList.Map(mapperUserWithFails)
	if err != nil {
		fmt.Printf("----- > Error %v\n", err)
	}

	resultsMap, err := newList.Map(mapperToGenerateMap)
	if err != nil {
		fmt.Printf("Error %v", err)
	}
	fmt.Println(resultsMap)

}

var mapperToGenerateList col.FnMapperList = func(mapper interface{}, index int) (key, value interface{}) {
	user1Item := mapper.(user)
	value = user1Item.name
	return
}

var mapperToGenerateMap col.FnMapperList = func(mapper interface{}, index int) (key, value interface{}) {
	value = mapper.(user).name
	key = index
	return
}

var mapperUserWithFails col.FnMapperList = func(item interface{}, index int) (key, value interface{}) {
	panic(fmt.Errorf("**** This is a Dummy fail -> %v", item))
}
```
Result of execution

```bash
$ go run main.go 
[Alvaro Sofia]
Recovered in f **** This is a Dummy fail -> {Alvaro 6 1}
ERROR: **** This is a Dummy fail -> {Alvaro 6 1}----- > Error **** This is a Dummy fail -> {Alvaro 6 1}
map[0:Alvaro 1:Sofia]

```
[Try this example](https://play.golang.org/p/Xpv9CBNiK5M)