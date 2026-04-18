
- **log** a message with timestamp.
	- log appender, bridge
	- logger providerA Logger Provider (sometimes called `LoggerProvider`) is a factory for `Logger`
	- logger A Logger creates log records. Loggers are created from Log Providers.
	- log record exporter.
	- log record.
- **span** A **span** represents a unit of work or operation, Spans are the building blocks of Traces. A span contains name, time-related data, [structured log messages](https://opentelemetry.io/docs/concepts/signals/traces/#span-events), and [other metadata (that is, Attributes)](https://opentelemetry.io/docs/concepts/signals/traces/#attributes) to provide information about the operation it tracks. [span attributes](https://opentelemetry.io/docs/concepts/observability-primer/#span-attributes)
- **trace** records the paths taken by requests (made by an application or end-user) as they propagate through multi-service architectures, like microservice and serverless applications
	- A Tracer Provider (sometimes called `TracerProvider`) is a factory for `Tracer`s. In most applications, a Tracer Provider is initialized once and its lifecycle matches the application’s lifecycle.
	- Tracer A Tracer creates spans containing more information about what is happening for a given operation, such as a request in a service. Tracers are created from Tracer Providers.
	- Tracer exporters. Trace Exporters send traces to a consumer. This consumer can be standard output for debugging and development-time, the OpenTelemetry Collector, or any open source or vendor backend of your choice.
	- Context propagation. Context Propagation is the core concept that enables Distributed Tracing. With Context Propagation, Spans can be correlated with each other and assembled into a trace, regardless of where Spans are generated.
- **Context** A **Context** is an object that contains the information for the sending and receiving service (or [execution unit](https://opentelemetry.io/docs/specs/otel/glossary/#execution-unit)) to correlate one signal with another. For example, if Service A calls Service B, then a span from Service A whose ID is in context will be used as the parent span for the next span created in Service B. The trace ID that is in context will be used for the next span created in Service B as well, which signifies that the span is part of the same trace as the span from Service A.
	- baggage. In OpenTelemetry, Baggage is contextual information that’s passed between spans.
	- baggage is not the same as span attribute.
- **Propagation**  is the mechanism that moves context between services and processes. It serializes or deserializes the context object and provides the relevant information to be propagated from one service to another.
- **Metrics** A **metric** is a **measurement** of a service captured at runtime. The moment of capturing a measurements is known as a **metric event**, which consists not only of the measurement itself, but also the time at which it was captured and associated metadata.
	- meter provider. A Meter Provider (sometimes called `MeterProvider`) is a factory for `Meter`s. In most applications, a Meter Provider is initialized once and its lifecycle matches the application’s lifecycle
	- meter. A Meter creates [metric instruments](https://opentelemetry.io/docs/concepts/signals/metrics/#metric-instruments), capturing measurements about a service at runtime.
	- metric exporter. Metric Exporters send metric data to a consumer. This consumer can be standard output for debugging during development, the OpenTelemetry Collector, or any open source or vendor backend of your choice.
	- metric instruments. created by meter.
	- aggregation. In addition to the metric instruments, the concept of **aggregations** is an important one to understand.

- **sampling**
	- head sampling. Head sampling is a sampling technique used to make a sampling decision as early as possible. A decision to sample or drop a span or trace is not made by inspecting the trace as a whole.
	- Tail sampling is where the decision to sample a trace takes place by considering all or most of the spans within the trace. Tail Sampling gives you the option to sample your traces based on specific criteria derived from different parts of a trace, which isn’t an option with Head Sampling.


# config gcp
[config](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/googlecloudexporter/README.md?plain=1)
[follow this](https://cloud.google.com/blog/topics/developers-practitioners/easy-telemetry-instrumentation-gke-opentelemetry-operator/)
```
apiVersion: opentelemetry.io/v1alpha1
kind: OpenTelemetryCollector
metadata:
  name: otel
spec:
  image: otel/opentelemetry-collector-contrib:0.90.0
  config: |
    receivers:
      otlp:
        protocols:
          grpc:
          http:
    processors:

    exporters:
      **googlecloud**:
      logging:
        loglevel: debug

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: []
          exporters: [logging, **googlecloud**]
```


![[opentelemetry.png]]
