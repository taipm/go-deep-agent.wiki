# Getting Started with go-deep-agent

## Installation

```bash
go get github.com/taipm/go-deep-agent
```

## Requirements

- Go 1.23 or higher
- OpenAI API key or compatible LLM endpoint

## Quick Start

### 1. Simple Chat

```go
package main

import (
    "context"
    "fmt"
    "log"
    
    "github.com/taipm/go-deep-agent/agent"
)

func main() {
    ctx := context.Background()
    
    response, err := agent.NewOpenAI("gpt-4o-mini", "your-api-key").
        Ask(ctx, "What is Go?")
    
    if err != nil {
        log.Fatal(err)
    }
    
    fmt.Println(response)
}
```

### 2. With Configuration

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithSystem("You are a helpful assistant").
    WithTemperature(0.7).
    WithMaxTokens(500).
    Ask(ctx, "Explain quantum computing")
```

### 3. Streaming Response

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    OnStream(func(content string) {
        fmt.Print(content)
    }).
    Stream(ctx, "Write a haiku about Go programming")
```

### 4. With Memory (Conversation History)

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithMemory()

// First message
response1, _ := agent.Ask(ctx, "My name is Alice")

// Second message - agent remembers context
response2, _ := agent.Ask(ctx, "What's my name?")
// Output: "Your name is Alice"
```

### 5. With Tool Calling

```go
weatherTool := agent.Tool{
    Name:        "get_weather",
    Description: "Get current weather",
    Parameters: map[string]interface{}{
        "type": "object",
        "properties": map[string]interface{}{
            "location": map[string]string{
                "type":        "string",
                "description": "City name",
            },
        },
        "required": []string{"location"},
    },
    Handler: func(args map[string]interface{}) (string, error) {
        return fmt.Sprintf("Weather in %s: Sunny, 22°C", args["location"]), nil
    },
}

response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithTools(weatherTool).
    WithAutoExecute(). // Auto-execute tool calls
    Ask(ctx, "What's the weather in Tokyo?")
```

### 6. With Vision (Multimodal)

```go
response, err := agent.NewOpenAI("gpt-4o", apiKey).
    WithImageURL("https://example.com/image.jpg").
    Ask(ctx, "What's in this image?")
```

## Configuration Options

### Model Configuration

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithTemperature(0.7).        // Creativity (0.0-2.0)
    WithMaxTokens(1000).          // Max response length
    WithTopP(0.9).                // Nucleus sampling
    WithFrequencyPenalty(0.5).    // Reduce repetition
    WithPresencePenalty(0.5).     // Encourage diversity
    WithSeed(42)                  // Reproducible outputs
```

### System Prompts

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithSystem("You are a helpful coding assistant specialized in Go").
    WithSystem("Always provide code examples with error handling")
```

Multiple system prompts are concatenated.

### Response Format

```go
// JSON mode
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithJSON()

// JSON Schema (structured output)
schema := map[string]interface{}{
    "type": "object",
    "properties": map[string]interface{}{
        "name": map[string]string{"type": "string"},
        "age":  map[string]string{"type": "number"},
    },
    "required": []string{"name", "age"},
}

agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithJSONSchema("user_info", schema)
```

## Error Handling

### Basic Error Handling

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    Ask(ctx, "Hello")

if err != nil {
    log.Printf("Error: %v", err)
    return
}
```

### With Retry & Backoff

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithRetry(3, 2*time.Second) // 3 retries, 2s exponential backoff

response, err := agent.Ask(ctx, "Hello")
// Automatically retries on transient errors
```

### Error Callbacks

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    OnError(func(err error) {
        log.Printf("Error occurred: %v", err)
        // Send to monitoring system
    })
```

## Advanced Features

### Stop Sequences

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithStop("END", "STOP").
    Ask(ctx, "Generate a story")
```

### Logprobs

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithLogprobs(true).
    WithTopLogprobs(5).
    Ask(ctx, "Hello")
```

### Token Usage Tracking

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey)

response, err := agent.Ask(ctx, "Hello")

usage := agent.GetLastUsage()
fmt.Printf("Tokens used: %d\n", usage.TotalTokens)
fmt.Printf("Prompt tokens: %d\n", usage.PromptTokens)
fmt.Printf("Completion tokens: %d\n", usage.CompletionTokens)
```

## Next Steps

- **[Examples](Examples)** - More code examples and use cases
- **[Why go-deep-agent vs openai-go](Why-go-deep-agent-vs-openai-go)** - Detailed comparison
- **[API Reference](https://pkg.go.dev/github.com/taipm/go-deep-agent/agent)** - Complete API documentation

## Common Issues

### API Key Not Set

```go
// Bad - hardcoded key
agent := agent.NewOpenAI("gpt-4o-mini", "sk-...")

// Good - from environment
apiKey := os.Getenv("OPENAI_API_KEY")
agent := agent.NewOpenAI("gpt-4o-mini", apiKey)
```

### Context Timeout

```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    Ask(ctx, "Long task...")
```

### Memory Management

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithMemory()

// Clear memory when needed
agent.ClearMemory()

// Or limit memory size
agent.WithMaxMemory(10) // Keep last 10 messages
```

## Support

- **Issues**: [GitHub Issues](https://github.com/taipm/go-deep-agent/issues)
- **Discussions**: [GitHub Discussions](https://github.com/taipm/go-deep-agent/discussions)
- **Examples**: [examples/](https://github.com/taipm/go-deep-agent/tree/main/examples)
