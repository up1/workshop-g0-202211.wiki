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

Usage
```
demo.Logger.Info("Hello World")
demo.Logger.Error("Not able to reach target.",zap.String("url", "somkiat.cc"))
}
```
