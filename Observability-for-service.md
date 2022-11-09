## 1. Application metric
* [Prometheus](https://prometheus.io/)
* [Fiber's middleware for Prometheus](fiberprometheus)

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


## 2. Distributed tracing
* [Zipkin](https://zipkin.io/) or [Jaeger](https://www.jaegertracing.io/)
* [OpenTelemetry for Fiber](https://github.com/gofiber/contrib/tree/main/otelfiber)


## 3. Centralized logging
* [Zap](https://github.com/uber-go/zap)
* [Go-zap with tracing](https://github.com/opentracing-contrib/go-zap)
