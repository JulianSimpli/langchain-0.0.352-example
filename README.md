# PyCode

AI-powered code generator that creates functions and their corresponding tests using LangChain and OpenAI.

## Features

- Generate code in any programming language
- Automatically create tests for generated code
- Command-line interface with customizable parameters

## Setup

1. Install dependencies:
```bash
uv sync
```

2. Create `.env` file with your OpenAI API key:
```
OPENAI_API_KEY=your_api_key_here
```

## Usage

```bash
python main.py --task "sort a list" --language "python"
```

### Parameters

- `--task`: Description of what the function should do (default: "return a list of numbers")
- `--language`: Programming language (default: "python")

## Example

```bash
python main.py --task "find the maximum value" --language "javascript"
```

Output: JavaScript function + corresponding test
