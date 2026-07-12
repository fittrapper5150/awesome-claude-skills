---
name: outpost-go-sdk
description: Sets up and uses the Outpost Go SDK (github.com/hookdeck/outpost/sdks/outpost-go) to manage tenants and destinations, and to publish webhook events from a Go application. Use when a user wants to integrate Hookdeck Outpost's webhook/event delivery infrastructure into a Go codebase.
---

# Outpost Go SDK

[Outpost](https://github.com/hookdeck/outpost) is an open-source, production-ready infrastructure for sending webhooks and delivering events from a platform to its customers' systems. It handles retries, multi-tenant isolation, delivery attempts, and destinations like webhooks, AWS SQS/EventBridge/S3, GCP Pub/Sub, RabbitMQ, and Kafka. This skill helps Claude wire the Go SDK into a project and use it correctly.

## When to Use This Skill

- A user wants to add outbound webhook/event delivery to a Go application via Outpost.
- A user needs to create or manage tenants, destinations, or event topics through the SDK.
- A user wants to publish events to Outpost from Go code.
- A user is debugging Outpost Go SDK client setup, authentication, or API calls.

## What This Skill Does

1. **Installs the SDK**: Adds `github.com/hookdeck/outpost/sdks/outpost-go` as a dependency.
2. **Initializes the client**: Configures authentication and server target correctly.
3. **Guides core operations**: Publishing events, and managing tenants/destinations through the right service methods.

## How to Use

### Installation

```bash
go get github.com/hookdeck/outpost/sdks/outpost-go
```

### Client Initialization

```go
import (
	outpostgo "github.com/hookdeck/outpost/sdks/outpost-go"
)

client := outpostgo.New(
	outpostgo.WithSecurity(os.Getenv("OUTPOST_API_KEY")),
)
```

**Never hardcode the bearer token/API key in source.** Read it from an environment variable or secret manager (e.g. `os.Getenv("OUTPOST_API_KEY")`) and keep it out of version control.

Other client options:

- `outpostgo.WithServerIndex(0)` - select a predefined server (`0` = production, `1` = localhost).
- `outpostgo.WithServerURL("https://self-hosted.example.com")` - point at a self-hosted Outpost instance.
- `outpostgo.WithRetryConfig(...)` - configure global retry behavior.
- `outpostgo.WithClient(customHTTPClient)` - supply a custom `*http.Client`.

### Publishing an Event

```go
package main

import (
	"context"
	"os"

	outpostgo "github.com/hookdeck/outpost/sdks/outpost-go"
	"github.com/hookdeck/outpost/sdks/outpost-go/models/components"
)

func main() {
	ctx := context.Background()

	client := outpostgo.New(
		outpostgo.WithSecurity(os.Getenv("OUTPOST_API_KEY")),
	)

	_, err := client.Publish(ctx, components.PublishRequest{
		ID:       outpostgo.Pointer("evt_abc123"),
		TenantID: outpostgo.Pointer("tenant_123"),
		Topic:    outpostgo.Pointer("user.created"),
		Data: map[string]any{
			"user_id": "userid",
		},
	})
	if err != nil {
		panic(err)
	}
}
```

### Managing Tenants and Destinations

The client exposes resource groups as fields/methods for the rest of the Outpost API surface:

- **Tenants** - upsert, list, get, delete tenants; retrieve customer portal URLs and JWTs.
- **Destinations** - create, list, update, delete, enable/disable delivery destinations.
- **Events** - list and retrieve past events.
- **Attempts** - list and retrieve delivery attempts.
- **Configuration** - get/update managed configuration.
- **Schemas** - list destination types and retrieve their schemas.
- **Metrics** - retrieve event and attempt metrics.
- **Health** - health check endpoint.

## Example

**User**: "Add code to publish a `order.completed` event to Outpost for tenant `acme_corp` whenever an order finishes."

**Output**: A Go function that builds a `components.PublishRequest` with `Topic: "order.completed"`, `TenantID: "acme_corp"`, and the order payload in `Data`, then calls `client.Publish(ctx, req)`, using a client built once at startup from `OUTPOST_API_KEY`.

## Tips

- Store the API key in an environment variable or secrets manager; treat it like any other bearer token.
- Use `WithServerIndex(1)` or `WithServerURL` when developing against a local/self-hosted Outpost instance instead of production.
- Use `outpostgo.Pointer(...)` to build pointer fields required by generated request structs.
- Check `err` from every SDK call — the SDK returns structured API errors that are useful for debugging failed publishes or destination misconfigurations.

## Common Use Cases

- Emitting product events (e.g. `user.created`, `order.completed`) to customers' configured webhook endpoints.
- Programmatically provisioning a new tenant and destination when a new customer signs up.
- Building an internal dashboard that reads event/attempt history via the SDK.
