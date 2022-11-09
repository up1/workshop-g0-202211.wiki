## Start code for workshop

```
import "net/http"

func CheckAllWebs(urls []string) map[string]bool {
	results := make(map[string]bool)
	for _, url := range urls {
		results[url] = checkWeb(url)
	}
	return results
}

func checkWeb(url string) bool {
	response, err := http.Head(url)
	if err != nil {
		return false
	}
	return response.StatusCode == http.StatusOK
}
```

Main
```
package main

import (
	"fmt"
	"mock"
)

func main() {

	websites := []string{
		"http://www.google.com",
		"http://www.somkiat.cc",
	}

	results := mock.CheckAllWebs(websites)

	for url, ok := range results {
		fmt.Println(url, " : ", ok)
	}

}
```

## Workshop 1
* Write test case ?
* What to test ?
* How to test ?
* Test double ?
