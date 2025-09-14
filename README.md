# LangChain Text Splitters

A collection of practical examples demonstrating different text splitting techniques using LangChain. This repository showcases various approaches to splitting text documents for better processing in language models and RAG (Retrieval-Augmented Generation) applications.

## 📁 Project Structure

```
langchain-text-splitters/
├── length_based.py              # Character-based text splitting
├── markdown_splitting.py        # Markdown-aware text splitting
├── python_code_splitting.py     # Python code-specific splitting
├── semantic_meaning_based.py    # Semantic chunking with embeddings
├── text_structure_based.py      # Recursive character text splitting
├── dl-curriculum.pdf           # Sample PDF document
└── README.md                   # This file
```

## 🚀 Features

This project demonstrates five different text splitting strategies:

### 1. **Length-Based Splitting** (`length_based.py`)
- Uses `CharacterTextSplitter` for simple character-based chunking
- Loads and splits PDF documents
- Configurable chunk size and overlap

### 2. **Markdown Splitting** (`markdown_splitting.py`)
- Uses `RecursiveCharacterTextSplitter` with Markdown language support
- Preserves markdown structure and formatting
- Ideal for documentation and structured text

### 3. **Python Code Splitting** (`python_code_splitting.py`)
- Language-aware splitting for Python code
- Maintains code structure and syntax integrity
- Perfect for code analysis and documentation

### 4. **Semantic Meaning-Based Splitting** (`semantic_meaning_based.py`)
- Uses `SemanticChunker` with OpenAI embeddings
- Splits text based on semantic similarity
- Advanced technique for maintaining contextual coherence

### 5. **Text Structure-Based Splitting** (`text_structure_based.py`)
- Uses `RecursiveCharacterTextSplitter` for general text
- Handles various text structures intelligently
- Good balance between simplicity and effectiveness

## 🛠️ Prerequisites

Before running the examples, make sure you have the following installed:

```bash
pip install langchain
pip install langchain-community
pip install langchain-experimental
pip install langchain-openai
pip install python-dotenv
```

## 📋 Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd langchain-text-splitters
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **For semantic splitting (optional):**
   - Create a `.env` file in the project root
   - Add your OpenAI API key:
     ```
     OPENAI_API_KEY=your_api_key_here
     ```

## 🎯 Usage

### Basic Text Splitting
```python
python length_based.py
python text_structure_based.py
```

### Language-Specific Splitting
```python
python markdown_splitting.py
python python_code_splitting.py
```

### Advanced Semantic Splitting
```python
python semantic_meaning_based.py
```

## 📊 Example Outputs

Each script demonstrates different splitting strategies:

- **Length-based**: Simple character chunks with configurable size
- **Markdown**: Preserves headers, lists, and formatting
- **Python code**: Maintains class and function boundaries
- **Semantic**: Groups related content based on meaning
- **Structure-based**: Intelligent recursive splitting

## 🔧 Configuration

### Chunk Size and Overlap
Most splitters support these key parameters:
- `chunk_size`: Maximum characters per chunk
- `chunk_overlap`: Characters to overlap between chunks
- `separator`: Character(s) to split on

### Semantic Chunking
For semantic splitting, you can adjust:
- `breakpoint_threshold_type`: "standard_deviation" or "percentile"
- `breakpoint_threshold_amount`: Threshold value (e.g., 3 for std dev)

## 📚 Use Cases

- **RAG Applications**: Prepare documents for retrieval-augmented generation
- **Document Processing**: Split large documents into manageable chunks
- **Code Analysis**: Process source code while maintaining structure
- **Content Management**: Organize and structure various text formats
- **AI/ML Pipelines**: Prepare text data for model training or inference

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [LangChain](https://github.com/langchain-ai/langchain) for providing excellent text processing tools
- OpenAI for embedding models used in semantic chunking
- The open-source community for continuous improvements

## 📞 Support

If you have any questions or run into issues, please:
1. Check the existing issues
2. Create a new issue with detailed information
3. Provide sample code and error messages

---

**Happy Text Splitting! 🎉**
