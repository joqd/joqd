# Hi, I'm Abolfazl 👋

```go
package main

import "fmt"

type Developer struct {
	Name     string
	Role     string
	Location string
	Stack    []string
	Current  string
	Contact  string
}

func (d Developer) String() string {
	return fmt.Sprintf("%s: %s @ %s", d.Name, d.Role, d.Location)
}

func main() {
	dev := Developer{
		Name:     "Abolfazl",
		Role:     "Go/Python Developer",
		Location: "Iran",
		Stack:    []string{"Go", "Python", "PostgreSQL", "Docker"},
		Current:  "Working...",
		Contact:  "rodxa@proton.me",
	}

	fmt.Println(dev)
}
```

[![GitHub](https://img.shields.io/badge/github-<username>-181717?logo=github)](https://github.com/joqd)
