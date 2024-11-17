## Basic 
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
sol
```
第一次 append：修改了共享的底層陣列，因此 a 的內容被改變。
第二次 append：容量不足時，b 分配新的底層陣列，與 a 分離。
修改 b[0]：因為分離後的底層陣列，a 不受影響。
```



- Modify it to print it orderly.
```go
func main() {
        values := []int{1,2,3,4,5,6,7,8}
        for _,v := range values {
                go func(){
                        println(v)
                }()
        }
}
```

my sol
```go

func main() {
	values := []int{1, 2, 3, 4, 5, 6, 7, 8}

	ch := make(chan int)

	for _, v := range values {
		
		go func(ch <-chan int) {
			fmt.Println(<-ch)
		}(ch)
		
		ch <- v
	}

	time.Sleep(1)
}


```





- implement `Set` data structure with `map[string]struct{}`

- start 3 goroutines to sequentially print "123" in a loop 100 times.

- write a program to limit the execution of 10 goroutines at a time, adding a new goroutine whenever one finishes execution.

- 1000 tasks(goroutines) and set each goroutine with a timeout of 1 second

- explain `sync.map`

- explain mutex, rwlock, spinlock under GMP



## Design

- job scheduler
```
You need to design and implement a system that is responsible for scheduling a large number of timed tasks and
ensuring that these tasks execute on time every night at 1 AM. Additionally, 
the system must handle exception scenarios and task retries, and 
efficiently handle message backlog and high load issues.
```