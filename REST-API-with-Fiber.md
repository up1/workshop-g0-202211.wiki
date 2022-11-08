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