```go
package main

import "fmt"

func main() {
	ch := make(chan int)
        // receiver first in go routine
	go func() {
		fmt.Println(<-ch)
	}()
        // then sender
	ch <- 1

}

```