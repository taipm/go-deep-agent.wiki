# Welcome to go-deep-agent! 🚀

A powerful yet simple LLM agent library for Go with a modern Fluent Builder API.

## 🆚 Why Choose go-deep-agent?

**60-80% less code** than openai-go with **10x better developer experience**.

👉 **[See detailed comparison →](Why-go-deep-agent-vs-openai-go)**

## 📚 Documentation

- **[Why go-deep-agent vs openai-go](Why-go-deep-agent-vs-openai-go)** - Detailed comparison with code examples
- **[Getting Started](Getting-Started)** - Installation and quick start
- **[Examples](Examples)** - Code examples and tutorials

## ✨ Key Features

- 🎯 **Fluent Builder API** - Natural method chaining
- 🖼️ **Multimodal Support** - GPT-4 Vision integration
- 🛠️ **Tool Calling** - Auto-execution support
- 🧠 **Auto Memory** - Conversation history management
- ⚡ **Error Recovery** - Built-in retry & backoff

## 🚀 Quick Example

```go
response, err := agent.NewOpenAI("gpt-4o-mini", apiKey).
    WithSystem("You are helpful").
    WithTemperature(0.7).
    WithMemory().
    Ask(ctx, "What is Go?")