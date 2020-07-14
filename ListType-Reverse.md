### Reverse
Reverse create a new ListType that is the reverse the elements of the original ListType.

 * Parameters:
    
 * Returns:
    1. ListType with the inverted data.
   

```go
package main

import (
	"fmt"

	col "github.com/jose78/go-collection/collections"
)

func main() {
	newList := col.GenerateList("Alvaro", "Sofia", "Mon", "Lore")
	fmt.Printf("default  ->%v\n", newList)
	fmt.Printf("Inverted ->%v\n", newList.Reverse())
}
```
Result of execution

```bash
$ go run main.go 
default  ->[Alvaro Sofia Mon Lore]
Inverted ->[Lore Mon Sofia Alvaro]
```
[Try this example](https://play.golang.org/p/qNkqUSUjsjb)