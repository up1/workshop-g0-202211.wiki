## Step 1 :: Hello API with [JSON](https://docs.gofiber.io/api/ctx#json)

main.go
```
package main

import (
	"log"

	"github.com/gofiber/fiber/v2"
)

func main() {
	app := fiber.New()

	app.Get("/", func(c *fiber.Ctx) error {
		return c.JSON(fiber.Map{
			"message": "Hello API",
		})
	})

	log.Fatal(app.Listen(":3000"))
}

```

Start server
```
$go run main.go
```

Go to url=http://localhost:3000/
```
{
  "message": "Hello API"
}
```

## Step 2 :: Working with Panic and recover

```
func main() {
	app := fiber.New()
	app.Get("/panic", withPanic)
	log.Fatal(app.Listen(":3000"))
}

func withPanic(c *fiber.Ctx) error {
	panic("Some error")
}
```

Go to url=http://localhost:3000/panic and see result !!

Fixed issue with [recover middleware](https://docs.gofiber.io/api/middleware/recover)
```
import (
	"log"

	"github.com/gofiber/fiber/v2"
	"github.com/gofiber/fiber/v2/middleware/recover"
)

func main() {
	app := fiber.New()
	app.Use(recover.New())

	app.Get("/panic", withPanic)
}
```

## Step 3 :: Refactor from main.go
* main.go
* router.go
* hello.go

### router.go
* Create router and config middleware
```
import "github.com/gofiber/fiber/v2"
import "github.com/gofiber/fiber/v2/middleware/recover"

func NewRouter() *fiber.App {
	app := fiber.New()
	app.Use(recover.New())
	return app
}
```

### hello.go
* Manage handler and add routing for hello
```
import "github.com/gofiber/fiber/v2"

func NewHello(app *fiber.App) {
	app.Get("/", helloHandler)
}

func helloHandler(c *fiber.Ctx) error {
	return c.JSON(fiber.Map{
		"message": "Hello API",
	})
}
```

### main.go
* Start program

```
func main() {
	app := demo.NewRouter()
	demo.NewHello(app)
	log.Fatal(app.Listen(":3000"))
}
```

## Step 4 :: [Testing with real server + fiber](https://github.com/gofiber/fiber/blob/master/app_test.go)

```
import (
	"demo"
	"io"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestSuccessWithHello(t *testing.T) {
	// Setup router
	app := demo.NewRouter()
	demo.NewHello(app)

	// Call Target endpoint
	req := httptest.NewRequest(http.MethodGet, "/", nil)
	res, _ := app.Test(req, -1)

	// Assert status code
	assert.Equal(t, 200, res.StatusCode)
	// Assert body
	body, err := io.ReadAll(res.Body)
	assert.Nil(t, nil, err)
	assert.Contains(t, string(body), "Hello")
}
```

### Reference websites
* https://golang.testcontainers.org/

## Step 5 :: Add [graceful shutdown](https://github.com/gofiber/fiber/issues/899)
```
package main

import (
	"fmt"
	"log"
	"os"
	"os/signal"

	"demo"
)

func main() {
	app := demo.NewRouter()
	demo.NewHello(app)

	c := make(chan os.Signal, 1)
        signal.Notify(c, os.Interrupt)
        go func() {
                <-c
                fmt.Println("Gracefully shutting down...")
                _ = app.Shutdown()
        }()

	log.Fatal(app.Listen(":3000"))
}

```

