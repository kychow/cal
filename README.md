# OpenTelemetry + Jaeger Example (TypeScript)

This project demonstrates how to set up Jaeger with OpenTelemetry to record and export traces in a TypeScript application.

## Prerequisites

- Node.js (v20 or higher recommended)
- Docker (for running Jaeger)

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start Jaeger using Docker:
```bash
docker-compose up -d
```

This will start Jaeger with:
- **Jaeger UI**: http://localhost:16686
- **OTLP HTTP endpoint**: http://localhost:4318

## Running the Example

Run the example application:
```bash
npm start
```

This will:
1. Initialize OpenTelemetry with Jaeger exporter
2. Create several example spans demonstrating different tracing patterns
3. Export the traces to Jaeger

## Viewing Traces

After running the example, open the Jaeger UI at http://localhost:16686

1. Select the service: `observability-example-service`
2. Click "Find Traces"
3. You should see the traces with spans like:
   - `doWork` - Main work span with attributes and events
   - `nestedWork` - Child span demonstrating span hierarchy
   - `parentWork` - Example of manual context propagation
   - `childWork` - Child span in parent context

## Project Structure

- `src/tracing.ts` - OpenTelemetry SDK initialization and configuration
- `src/index.ts` - Example application with various span recording patterns
- `docker-compose.yml` - Jaeger container configuration

## Key Concepts Demonstrated

### 1. Creating Spans
```typescript
const span = tracer.startSpan('spanName');
// ... do work ...
span.end();
```

### 2. Active Spans (Automatic Context Propagation)
```typescript
tracer.startActiveSpan('spanName', async (span) => {
  // Child spans created here will automatically be linked
  span.end();
});
```

### 3. Adding Attributes
```typescript
span.setAttribute('key', 'value');
```

### 4. Adding Events
```typescript
span.addEvent('eventName', { attribute: 'value' });
```

### 5. Error Handling
```typescript
try {
  // ... work ...
} catch (error) {
  span.recordException(error);
  span.setStatus({ code: SpanStatusCode.ERROR });
}
```

### 6. Manual Context Propagation
```typescript
const ctx = trace.setSpan(context.active(), parentSpan);
await context.with(ctx, async () => {
  // Child spans here will be linked to parentSpan
});
```

## Configuration

### Changing the Service Name

Edit `src/tracing.ts`:
```typescript
resource: new Resource({
  [ATTR_SERVICE_NAME]: 'your-service-name',
})
```

### Using a Different Jaeger Endpoint

Edit `src/tracing.ts`:
```typescript
const traceExporter = new OTLPTraceExporter({
  url: 'http://your-jaeger-host:4318/v1/traces',
});
```

## Cleanup

Stop Jaeger:
```bash
docker-compose down
```

## Learn More

- [OpenTelemetry JavaScript Documentation](https://opentelemetry.io/docs/languages/js/)
- [Jaeger Documentation](https://www.jaegertracing.io/docs/)
- [OpenTelemetry API Reference](https://open-telemetry.github.io/opentelemetry-js/)
