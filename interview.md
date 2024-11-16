### slice
explain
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