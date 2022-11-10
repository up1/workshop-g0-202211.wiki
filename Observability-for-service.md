# Observability for service
* Health check
* Application metric
* Distributed tracing
* Centralized logging

## Health check
* Liveness
* Readiness

```
import (
	"github.com/gofiber/fiber/v2"
)

func NewHealthCheck(app *fiber.App) {
	app.Get("/health", checkDependencies)
}

func checkDependencies(c *fiber.Ctx) error {
	// Check MongoDB
	client, err := NewMongoClient("mongodb://user:pass@128.199.205.113:27017")
	if err != nil {
		return c.Status(500).JSON(fiber.Map{
			"mongodb": "Not OK",
		})
	}
	defer Disconnect(client)

	return c.JSON(fiber.Map{
		"mongodb": "OK",
	})
}
```


## Application metric
* [Prometheus](https://prometheus.io/)
* [Fiber's middleware for Prometheus](https://github.com/ansrivas/fiberprometheus)

```
import (
	"github.com/ansrivas/fiberprometheus/v2"
)

func NewRouter() *fiber.App {
	app := fiber.New()

	prometheus := fiberprometheus.New("demo-service")
	prometheus.RegisterAt(app, "/metrics")
	app.Use(prometheus.Middleware)

	return app
}
```

Access url of metric = http://localhost:3000/metrics


## Distributed tracing
* [Zipkin](https://zipkin.io/) or [Jaeger](https://www.jaegertracing.io/)
* [OpenTelemetry for Fiber](https://github.com/gofiber/contrib/tree/main/otelfiber)


tracer.go with Zipkin + OpenTelemetry
```
import (
	"log"
	"os"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/exporters/zipkin"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
        semconv "go.opentelemetry.io/otel/semconv/v1.12.0"
)

var logger = log.New(os.Stderr, "zipkin-example", log.Ldate|log.Ltime|log.Llongfile)

func InitTracer(url string, service_name string) (*sdktrace.TracerProvider, error) {
	exporter, err := zipkin.New(
		url,
		zipkin.WithLogger(logger),
	)
	if err != nil {
		return nil, err
	}

	batcher := sdktrace.NewBatchSpanProcessor(exporter)

	tp := sdktrace.NewTracerProvider(
		sdktrace.WithSpanProcessor(batcher),
		sdktrace.WithResource(resource.NewWithAttributes(
			semconv.SchemaURL,
			semconv.ServiceNameKey.String(service_name),
		)),
	)
	otel.SetTracerProvider(tp)
	otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(propagation.TraceContext{}, propagation.Baggage{}))

	return tp, nil
}
```

Initial tracer
```
// Tracer
tp, err := demo.InitTracer("http://128.199.205.113:9411/api/v2/spans", "demo-api")
if err != nil {
	log.Fatal(err)
}
defer func ()  {
	tp.Shutdown(context.Background())
}()
```
Add middleware
```
import "github.com/gofiber/contrib/otelfiber"

app.Use(otelfiber.Middleware("my-server"))
```

Using in handler
```
import (
	"github.com/gofiber/fiber/v2"
	"go.mongodb.org/mongo-driver/mongo"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	oteltrace "go.opentelemetry.io/otel/trace"
)

var tracer = otel.Tracer("demo-api")

func helloHandler(client *mongo.Client) fiber.Handler {
	return func(c *fiber.Ctx) error {

		_, span := tracer.Start(c.UserContext(), "helloHandler", oteltrace.WithAttributes(attribute.String("layer", "handler")))
		defer span.End()

		return c.JSON(fiber.Map{
			"message": "Hello API",
		})
	}
}


func todoNext(ctx context.Context) {
	_, span := tracer.Start(ctx, "todoNext")
	defer span.End()
	time.Sleep(20 * time.Nanosecond)
}
```

Call External Service
```
func CallExternalApi(ctx context.Context) {
	ctx, span := tracer.Start(ctx, "CallExternalApi")
	defer span.End()

	var body []byte
	client := http.Client{Transport: otelhttp.NewTransport(http.DefaultTransport)}
	tr := otel.Tracer("hello/gateway")
	err := func(ctx context.Context) error {
		ctx, span := tr.Start(ctx, "say hello", oteltrace.WithAttributes(semconv.PeerServiceKey.String("other-service")))
		defer span.End()

		ctx = httptrace.WithClientTrace(ctx, otelhttptrace.NewClientTrace(ctx))
		req, _ := http.NewRequestWithContext(ctx, "GET", "http://localhost:4000", nil)

		res, err := client.Do(req)
		if err != nil {
			panic(err)
		}
		body, err = ioutil.ReadAll(res.Body)
		_ = res.Body.Close()

		return err
	}(ctx)

	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("Response Received: %s\n", body)
}
```

Other Service Handler
```
var tracer = otel.Tracer("other-api")

func otherHandler(c *fiber.Ctx) error {
	_, span := tracer.Start(c.UserContext(), "other-service")
	defer span.End()

	return c.JSON(fiber.Map{
		"message": "Call other api",
	})
}
```


## Centralized logging
* [Zap](https://github.com/uber-go/zap)
* [Go-zap with tracing](https://github.com/opentracing-contrib/go-zap)

logger.go
```
import (
	"os"

	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
)

var Logger *zap.Logger

func InitializeLogger() {
	config := zap.NewProductionEncoderConfig()
	config.EncodeTime = zapcore.ISO8601TimeEncoder
	fileEncoder := zapcore.NewJSONEncoder(config)
	consoleEncoder := zapcore.NewConsoleEncoder(config)
	logFile, _ := os.OpenFile("log.json", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
	writer := zapcore.AddSync(logFile)
	defaultLogLevel := zapcore.DebugLevel
	core := zapcore.NewTee(
		zapcore.NewCore(fileEncoder, writer, defaultLogLevel),
		zapcore.NewCore(consoleEncoder, zapcore.AddSync(os.Stdout), defaultLogLevel),
	)
	Logger = zap.New(core, zap.AddCaller(), zap.AddStacktrace(zapcore.ErrorLevel))
}
```

Initial Logging
```
demo.InitializeLogger()
```

Usage
```
demo.Logger.Info("Hello World")
demo.Logger.Error("Not able to reach target.",zap.String("url", "somkiat.cc"))
```

With tracing
```
func helloHandler(client *mongo.Client) fiber.Handler {
	return func(c *fiber.Ctx) error {

		_, span := tracer.Start(c.Context(), "helloHandler", oteltrace.WithAttributes(attribute.String("layer", "handler")))
		defer span.End()

		Logger.Info("demo", zap.String("traceId", span.SpanContext().TraceID().String()))

		
	}
}
```
