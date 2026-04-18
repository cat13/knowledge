## why we need monitor and tracing in vivihealth

Vivi Health's backend services are built on a micro-service infrastructure, split into seven services. These services were created and developed by different developers, both in-house and externally. This has led to inconsistencies as they did not follow the same design principles and rules, making it difficult to maintain and troubleshoot issues.

Any small changes now pose a challenge because it's unclear what might break. While QA performs testing, manual testing only verifies the features they consider. We've often seen modifications break features outside of QA's testing coverage because it's unclear how changes will affect different parts of the service.

  

## why now?

The technical debt has reached a level that jeopardizes the security of our app. The current app has too many high and critical risk dependencies that can only be fixed by upgrading to the latest Java version, container version, and Spring version.

The challenge is that these types of changes might break features without any compile errors. Consequently, we need monitoring or tracing tools to raise alerts in advance.

We need an automatic monitor to oversee the upgrade we plan to implement, ensuring nothing goes wrong.

  

## what monitor we need?

- Synthetic heartbeat for each microservice
- Error status code count for both HTTP and gRPC internal calls
- Error status code count for external HTTP REST calls

  

## Tasks to complete before creating the monitors.

Currently, we are using Google's profiler_java_agent to automatically profile our application. However, this is antiquated infrastructure and is no longer supported. The standard is now OpenTelemetry, so we need to replace profiler_java_agent with OpenTelemetry. Here are the steps that need to be done:

- Replace profiler_java_agent with the OpenTelemetry agent.
- Add a listener to receive instruments sent from the OpenTelemetry agent.
- Forward events received by the listener to the GCP monitor server.