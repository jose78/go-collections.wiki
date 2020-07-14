### JoinAsString
JoinAsString concatenates all elements as string.

 * Parameters:
    1. string - It will be used to separate the elements.
 * Returns:
    1. string with all data joined as string
   

```go
package main

import (
	"fmt"

	col "github.com/jose78/go-collection/collections"
)

func main() {
	newList := col.GenerateList("Alvaro", "Sofia", "Mon", "Lore")
	fmt.Printf("default  ->%v\n", newList)
	fmt.Printf("Inverted ->%v\n", newList.JoinAsString("- (♥) -"))
}
```
Result of execution

```bash
$ go run main.go default  ->[Alvaro Sofia Mon Lore]
Inverted ->Alvaro- (♥) -Sofia- (♥) -Mon- (♥) -Lore
```
[Try this example](https://play.golang.org/p/6mh9jtwgcpX)