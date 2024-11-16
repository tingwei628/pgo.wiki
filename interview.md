- explain
```go

func main() {
   a := []int{1, 2, 3}
   b := a[:2]

   b = append(b, 4)
   fmt.Println(a) 

   b = append(b, 5)
   fmt.Println(a)  

   b[0] = 10
   fmt.Println(a)  
}

/*
[1,2,4]
[1,2,4]
[1,2,4]
*/
```

- implement `Set` data structure with `map[string]struct{}`

- start 3 goroutines to sequentially print "123" in a loop 100 times.

- write a program to limit the execution of 10 goroutines at a time, adding a new goroutine whenever one finishes execution.

- 1000 tasks(goroutines) and set each goroutine with a timeout of 1 second

- explain `sync.map`

- explain mutex, rwlock, spinlock under GMP