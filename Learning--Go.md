

## Hello World 
the ubiquitous hello world 

```go
package main
import "fmt"
// this is a comment
func main() {
 fmt.Println("Hello World")
}
```
Note: convention with capital "P" on Println 

to compile and run 
```go
go run hello.go 
```
to build a binary 
```go
go build hello.go
```


## Strings 
String literals can be created using double quotes
```"Hello World"``` or back ticks ``` `Hello World ` ```. The difference
between these is that
*  double quoted strings cannot contain newlines and they allow special escape sequences.
For example \n \t etc
