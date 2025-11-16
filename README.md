# Personal Sidekick - LangGraph-Powered AI Assistant

A sophisticated AI assistant built with **LangGraph** that demonstrates advanced state machine orchestration, tool integration, and self-evaluation capabilities. This project showcases expertise in building production-ready agentic systems with iterative refinement and quality control.

## 🎯 Project Overview

Personal Sidekick is an intelligent co-worker that can autonomously complete complex tasks by:
- **Iteratively working** on tasks until success criteria are met
- **Self-evaluating** its work quality through a dedicated evaluator node
- **Dynamically routing** between worker and tool execution based on state
- **Maintaining conversation context** through checkpointed memory
- **Integrating multiple tools** for web browsing, file operations, code execution, and more

## 🏗️ Architecture & LangGraph Expertise

### State Graph Design

The application leverages LangGraph's `StateGraph` to create a sophisticated workflow with multiple nodes and conditional routing:

```python
graph_builder = StateGraph(State)
graph_builder.add_node("worker", self.worker)
graph_builder.add_node("tools", ToolNode(tools=self.tools))
graph_builder.add_node("evaluator", self.evaluator)
```

### Key Architectural Patterns

#### 1. **Typed State Management**
Uses `TypedDict` with `Annotated` types for type-safe state management:
```python
class State(TypedDict):
    messages: Annotated[List[Any], add_messages]
    success_criteria: str
    feedback_on_work: Optional[str]
    success_criteria_met: bool
    user_input_needed: bool
```

#### 2. **Conditional Edge Routing**
Implements intelligent routing logic that determines the next step based on state:
- **Worker Router**: Routes to tools if tool calls are needed, otherwise to evaluator
- **Evaluation Router**: Routes back to worker if criteria not met, or to END if complete

```python
def worker_router(self, state: State) -> str:
    last_message = state["messages"][-1]
    if hasattr(last_message, "tool_calls") and last_message.tool_calls:
        return "tools"
    else:
        return "evaluator"
```

#### 3. **Self-Evaluation Pattern**
Implements a dedicated evaluator node that uses structured output to assess work quality:
- Uses Pydantic models for structured evaluation
- Provides feedback for iterative improvement
- Determines if success criteria are met or if user input is needed

```python
class EvaluatorOutput(BaseModel):
    feedback: str
    success_criteria_met: bool
    user_input_needed: bool
```

#### 4. **Memory & Checkpointing**
Leverages LangGraph's checkpointing system for conversation persistence:
```python
self.memory = MemorySaver()
self.graph = graph_builder.compile(checkpointer=self.memory)
```

#### 5. **Tool Integration**
Seamlessly integrates multiple tool types:
- **Playwright Browser Toolkit**: Web navigation and interaction
- **File Management Tools**: File operations in a sandboxed environment
- **Python REPL**: Code execution for computational tasks
- **Search Tools**: Google Serper API and Wikipedia integration
- **Custom Tools**: Push notifications via Pushover API

#### 6. **Async/Await Support**
Fully asynchronous implementation for efficient I/O operations:
- Async tool setup (Playwright browser initialization)
- Async graph invocation
- Proper resource cleanup with async context management

## 🚀 Features

- **Autonomous Task Completion**: Works iteratively until success criteria are met
- **Quality Assurance**: Built-in evaluator ensures output meets requirements
- **Multi-Tool Capabilities**: Web browsing, file operations, code execution, search
- **Conversation Memory**: Maintains context across interactions
- **User Feedback Loop**: Can request clarifications when needed
- **Modern UI**: Gradio-based interface for easy interaction

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key
- Google Serper API key (optional, for search functionality)
- Pushover credentials (optional, for notifications)

## 🔧 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Personal-Sidekick
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install langgraph langchain langchain-openai langchain-community langchain-experimental gradio playwright python-dotenv requests pydantic
```

4. Install Playwright browsers:
```bash
playwright install chromium
```

5. Create a `.env` file with your API keys:
```env
OPENAI_API_KEY=your_openai_api_key
SERPER_API_KEY=your_serper_api_key  # Optional
PUSHOVER_TOKEN=your_pushover_token  # Optional
PUSHOVER_USER=your_pushover_user    # Optional
```

## 🎮 Usage

Run the application:
```bash
python app.py
```

The Gradio interface will open in your browser. You can:
1. Enter your request in the message box
2. Specify success criteria for the task
3. Click "Go!" to start the assistant
4. The assistant will work iteratively until criteria are met

## 🧠 LangGraph Concepts Demonstrated

### 1. **State Graph Construction**
- Building complex workflows with multiple nodes
- Defining state schema with type safety
- Compiling graphs with checkpointers

### 2. **Conditional Routing**
- Dynamic decision-making based on state
- Routing between nodes based on tool calls
- Evaluation-based loop control

### 3. **Tool Integration**
- Binding tools to LLM instances
- Using `ToolNode` for automatic tool execution
- Custom tool creation and integration

### 4. **Structured Outputs**
- Using Pydantic models for type-safe outputs
- Structured evaluation with `with_structured_output()`

### 5. **Memory Management**
- Thread-based conversation persistence
- State checkpointing and restoration
- Resource cleanup and lifecycle management

### 6. **Async Operations**
- Async graph invocation
- Async tool initialization
- Proper async resource management

## 📁 Project Structure

```
Personal-Sidekick/
├── app.py                 # Gradio UI and application entry point
├── sidekick.py           # Core LangGraph implementation
├── sidekick_tools.py     # Tool definitions and setup
├── .env                  # Environment variables (not in repo)
└── README.md             # This file
```

## 🔍 Technical Highlights

- **Type Safety**: Extensive use of TypedDict, Pydantic models, and type hints
- **Error Handling**: Graceful cleanup of resources (browser, playwright)
- **Modular Design**: Separation of concerns (graph logic, tools, UI)
- **Production Patterns**: Checkpointing, state management, async operations
- **Extensibility**: Easy to add new tools or modify graph structure

## 🎓 Learning Outcomes

This project demonstrates:
- Advanced LangGraph state machine design
- Multi-agent patterns (worker + evaluator)
- Tool orchestration and integration
- Quality control through self-evaluation
- Production-ready async patterns
- Type-safe state management

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 🔗 Technologies Used

- **LangGraph**: State machine orchestration
- **LangChain**: LLM integration and tooling
- **OpenAI GPT-4o-mini**: Language model
- **Gradio**: Web interface
- **Playwright**: Browser automation
- **Pydantic**: Data validation and structured outputs

---

Built with ❤️ using LangGraph to showcase advanced agentic AI system design.

