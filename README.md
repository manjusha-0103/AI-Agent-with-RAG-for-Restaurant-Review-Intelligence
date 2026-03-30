# LocalAIAgentWithRAG

## Instructions to run project
- Install Ollma on your system first \
  Reference URL: https://ollama.com/download/windows

- Add Following models with following commands
  ```
      $ ollama run llama3.2
      $ ollama pull mxbai-embed-large
      
  ```
- Clone this repository
  ```
      $ git clone https://github.com/manjusha-0103/AI-Agent-with-RAG-for-Restaurant-Review-Intelligence.git
    
  ```
- Follow following commands
  ```
      $ cd AI-Agent-with-RAG-for-Restaurant-Review-Intelligence
      $ python -m venv venv
  ```
  For windows
  ```
      $ venv\Scripts\activate
      $ pip install -r requirements.txt
      $ python main.py
  ```
  For Linux
  ```
      $ source venv\bin\activate
      $ pip install -r requirements.txt
      $ python main.py
  ```
After running this app ask the questions to agent regarding PIZZA Restaurant quality, services, what they offers to customers as like. And agent will answer the questions.
    
  
