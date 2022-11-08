# Working with dependencies in REST API
* Configuration
* Database
  * SQL
  * NoSQL

## Configuration in app
* [go .env](https://github.com/joho/godotenv)
* [Environment Variable from OS](https://pkg.go.dev/os#Getenv)
* [Flag](https://pkg.go.dev/flag)

Example with flag
```
// Declaration
var server = flag.String("server", ":1323", "Host") 
var url = flag.String("url", "mongodb://user:pass@167.172.76.207:27017", "Host") 

// Parse
flag.Parse()

// Using
client := internal.NewMongoClient(*url)
e.Logger.Fatal(e.Start(*server))
```

## Working with [MongoDB](https://www.mongodb.com/docs/drivers/go/current/)

mongodb.go
```
import (
	"context"
	"fmt"

	"go.mongodb.org/mongo-driver/mongo"
	"go.mongodb.org/mongo-driver/mongo/options"
	"go.mongodb.org/mongo-driver/mongo/readpref"
)

func NewMongoClient(url string) *mongo.Client {
	client, err := mongo.Connect(context.TODO(), options.Client().ApplyURI(url))
	if err != nil {
		panic(err)
	}
	defer func() {
		if err = client.Disconnect(context.TODO()); err != nil {
			panic(err)
		}
	}()
	if err := client.Ping(context.TODO(), readpref.Primary()); err != nil {
		panic(err)
	}
	fmt.Println("Successfully connected and pinged.")
	return client
}
```

How to create and send a connection to target handler/router ?
* Global variable
* Dependency injection
* Context

Create a connection
```
var url = flag.String("url", "mongodb://user:pass@128.199.205.113:27017", "Host") 

func main() {
	// Connect to mongodb
	flag.Parse()
	client := demo.NewMongoClient(*url)

	app := demo.NewRouter()
	demo.NewHello(app, client)
}
```

hello.go => receive a connection
```
func NewHello(app *fiber.App, client *mongo.Client) {
	app.Get("/", helloHandler(client))
}

func helloHandler(client *mongo.Client) fiber.Handler {
	return func(c *fiber.Ctx) error {
		return c.JSON(fiber.Map{
			"message": "Hello API",
		})
	}
}

```
