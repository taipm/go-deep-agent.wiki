# Examples

Comprehensive examples demonstrating various features of go-deep-agent.

## 📂 Example Files

All examples are available in the [examples/](https://github.com/taipm/go-deep-agent/tree/main/examples) directory.

### Basic Examples

#### 1. [Simple Chat](https://github.com/taipm/go-deep-agent/blob/main/examples/simple_chat.go)

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    Ask(ctx, "What is Go?")
```

**Features**: Basic question-answering

#### 2. [Streaming Response](https://github.com/taipm/go-deep-agent/blob/main/examples/streaming.go)

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    OnStream(func(content string) {
        fmt.Print(content)
    }).
    Stream(ctx, "Write a haiku")
```

**Features**: Real-time streaming output

#### 3. [Memory/Context Management](https://github.com/taipm/go-deep-agent/blob/main/examples/memory.go)

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithMemory()

agent.Ask(ctx, "My name is Alice")
agent.Ask(ctx, "What's my name?") // Remembers context
```

**Features**: Conversation history, context retention

### Advanced Examples

#### 4. [Tool Calling](https://github.com/taipm/go-deep-agent/blob/main/examples/tool_calling.go)

```go
weatherTool := agent.Tool{
    Name:        "get_weather",
    Description: "Get current weather",
    Handler: func(args map[string]interface{}) (string, error) {
        return fmt.Sprintf("Weather: Sunny, 22°C"), nil
    },
}

response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithTools(weatherTool).
    WithAutoExecute().
    Ask(ctx, "What's the weather?")
```

**Features**: Function calling, auto-execution, tool integration

#### 5. [Multimodal/Vision](https://github.com/taipm/go-deep-agent/blob/main/examples/builder_multimodal.go)

```go
// From URL
response, err := agent.NewOpenAI("gpt-4o", apiKey).
    WithImageURL("https://example.com/image.jpg").
    Ask(ctx, "What's in this image?")

// From local file
response, err := agent.NewOpenAI("gpt-4o", apiKey).
    WithImageFile("photo.jpg").
    Ask(ctx, "Describe this image")

// Multiple images
response, err := agent.NewOpenAI("gpt-4o", apiKey).
    WithImageURL("image1.jpg").
    WithImageURL("image2.jpg").
    Ask(ctx, "Compare these images")
```

**Features**: Image analysis, multi-image support, vision capabilities

#### 6. [JSON Mode & Structured Output](https://github.com/taipm/go-deep-agent/blob/main/examples/json_mode.go)

```go
// Simple JSON mode
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithJSON().
    Ask(ctx, "Generate user profile")

// JSON Schema (structured output)
schema := map[string]interface{}{
    "type": "object",
    "properties": map[string]interface{}{
        "name": map[string]string{"type": "string"},
        "age":  map[string]string{"type": "number"},
    },
}

response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithJSONSchema("user", schema).
    Ask(ctx, "Create user profile for Alice, 25")
```

**Features**: JSON formatting, structured data extraction, schema validation

#### 7. [Error Handling & Retry](https://github.com/taipm/go-deep-agent/blob/main/examples/error_handling.go)

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithRetry(3, 2*time.Second).
    OnError(func(err error) {
        log.Printf("Error: %v", err)
    })

response, err := agent.Ask(ctx, "Hello")
```

**Features**: Automatic retry, exponential backoff, error callbacks

#### 8. [Ollama Integration](https://github.com/taipm/go-deep-agent/blob/main/examples/ollama_example.go)

```go
response, err := agent.NewOpenAI("llama2", "").
    WithBaseURL("http://localhost:11434/v1").
    Ask(ctx, "What is Go?")
```

**Features**: Local LLM support, Ollama compatibility

### Builder Pattern Examples

#### 9. [Fluent Builder API](https://github.com/taipm/go-deep-agent/blob/main/examples/builder_example.go)

```go
agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithSystem("You are a helpful assistant").
    WithTemperature(0.7).
    WithMaxTokens(500).
    WithMemory().
    WithRetry(3, 2*time.Second).
    OnStream(func(content string) {
        fmt.Print(content)
    })

response, err := agent.Stream(ctx, "Tell me about Go")
```

**Features**: Method chaining, configuration composition

## 🎯 Use Case Examples

### Example 1: Simple Chatbot

```go
func main() {
    agent := agent.NewOpenAI("gpt-4o-mini", os.Getenv("OPENAI_API_KEY")).
        WithSystem("You are a friendly chatbot").
        WithMemory()
    
    scanner := bufio.NewScanner(os.Stdin)
    for {
        fmt.Print("You: ")
        if !scanner.Scan() {
            break
        }
        
        response, err := agent.Ask(context.Background(), scanner.Text())
        if err != nil {
            log.Fatal(err)
        }
        
        fmt.Printf("Bot: %s\n", response)
    }
}
```

**30 lines** vs **150+ lines** with openai-go (80% reduction)

### Example 2: Code Assistant

```go
func main() {
    agent := agent.NewOpenAI("gpt-4o-mini", apiKey).
        WithSystem("You are a Go programming expert").
        WithSystem("Always provide code examples with error handling").
        WithTemperature(0.3) // Lower temperature for code
    
    response, err := agent.Ask(ctx, 
        "How do I read a JSON file in Go?")
    
    fmt.Println(response)
}
```

### Example 3: Data Extraction

```go
schema := map[string]interface{}{
    "type": "object",
    "properties": map[string]interface{}{
        "name":    map[string]string{"type": "string"},
        "email":   map[string]string{"type": "string"},
        "company": map[string]string{"type": "string"},
    },
}

response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithJSONSchema("contact", schema).
    Ask(ctx, "Extract contact info: John works at Acme Corp, email: john@acme.com")

// Response is valid JSON matching schema
```

### Example 4: Image Analysis Pipeline

```go
func analyzeImages(imageURLs []string) error {
    agent := agent.NewOpenAI("gpt-4o", apiKey)
    
    for _, url := range imageURLs {
        response, err := agent.
            WithImageURL(url).
            Ask(ctx, "Describe this image and identify any text")
        
        if err != nil {
            return err
        }
        
        fmt.Printf("Image %s: %s\n", url, response)
        agent.ClearImages() // Clear for next image
    }
    
    return nil
}
```

## 🚀 Running Examples

### Clone Repository

```bash
git clone https://github.com/taipm/go-deep-agent.git
cd go-deep-agent/examples
```

### Set API Key

```bash
export OPENAI_API_KEY="your-api-key"
```

### Run Example

```bash
# Simple chat
go run simple_chat.go

# Streaming
go run streaming.go

# Tool calling
go run tool_calling.go

# Multimodal
go run builder_multimodal.go

# Ollama (requires Ollama running)
go run ollama_example.go
```

## 📖 Learn More

- **[Getting Started](Getting-Started)** - Installation and basic usage
- **[Why go-deep-agent vs openai-go](Why-go-deep-agent-vs-openai-go)** - Detailed comparison
- **[API Reference](https://pkg.go.dev/github.com/taipm/go-deep-agent/agent)** - Complete documentation

## 💡 Tips

1. **Start Simple**: Begin with simple chat examples, then add features
2. **Use Memory**: Enable `WithMemory()` for conversation context
3. **Handle Errors**: Always use `WithRetry()` for production
4. **Stream Large Responses**: Use `Stream()` for better UX
5. **Structure Output**: Use `WithJSONSchema()` for data extraction
6. **Local Testing**: Use Ollama for free local development

## 🤝 Contributing Examples

Have a great example? Submit a PR!

```bash
# Create new example
cd examples
touch my_example.go

# Add documentation here in wiki
# Submit PR to main repository
```

## 📝 Example Template

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"
    
    "github.com/taipm/go-deep-agent/agent"
)

func main() {
    ctx := context.Background()
    apiKey := os.Getenv("OPENAI_API_KEY")
    
    // Your example code here
    response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
        Ask(ctx, "Your prompt")
    
    if err != nil {
        log.Fatal(err)
    }
    
    fmt.Println(response)
}
```
