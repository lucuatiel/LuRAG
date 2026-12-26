# LuRAG 1.0.0

**A Local AI Assistant & Knowledge Base**  
**Developed by Amir H. Ghafari**

LuRAG is a command-line AI assistant and local knowledge base. It indexes PDF documents and ZIM archives, retrieves relevant passages using full-text and embedding-based search, and sends the selected evidence to a compatible chat model through an HTTP API.

This guide explains how to download, install, configure, and start using LuRAG.

## Features

- PDF and ZIM document indexing
- Optional OCR for scanned PDF pages using Tesseract
- SQLite-based knowledge-base storage
- Full-text and vector-based hybrid retrieval
- Configurable chat and embedding models
- Medical and general answer modes
- Multiple databases and persistent chats
- Per-chat source inclusion and exclusion
- Evidence references and PDF coordinates
- Command completion and contextual command help

LuRAG is an application, not a model runtime. You must provide a compatible chat model and embedding model through a local or network-accessible API.

---

## 1. System Requirements

### Required

- A supported operating system and CPU architecture for which a LuRAG release is available.
- A compatible chat model API.
- A compatible embedding model API.
- Sufficient disk space for databases, documents, and model files.

### Optional

- Tesseract OCR and English language data if you intend to index scanned PDF pages.
- A compatible local model runtime such as Ollama.

**Important:** LuRAG is distributed as a prebuilt application. Users should download and run the official release package. Building or compiling LuRAG from source is not part of the end-user installation process and is reserved for the development team.

Model runtimes, model weights, and Tesseract are separate dependencies and are not necessarily included in the LuRAG release package.

---

## 2. Download and Install LuRAG

LuRAG is distributed through the project's GitHub Releases.

1. Open the project's GitHub repository.
2. Navigate to **Releases**.
3. Select the version you want.
4. Download the release asset matching your operating system and CPU architecture.
5. Follow the platform-specific instructions included with that release.

Do not download the repository source archive as an installation package. Use the official release asset.

The available release assets determine which operating systems and architectures are supported. If an asset for your platform is not listed, that platform is not provided by the release.

---

## 3. Install and Configure a Model Runtime

LuRAG requires two model roles:

| Model role | Purpose |
|---|---|
| Chat | Generates answers using retrieved evidence |
| Embedding | Converts document chunks and questions into vectors |

This guide uses [Ollama](https://ollama.com/) as an example.

### Install Ollama

Download and install Ollama for your operating system:

- [Ollama Download](https://ollama.com/download)
- [Ollama Documentation](https://docs.ollama.com/)

Make sure the Ollama service is running.

Download one chat model and one embedding model. For example:

```bash
ollama pull gemma3:4b
ollama pull nomic-embed-text
```

These are example models, not fixed requirements. Choose models appropriate for your hardware.

To see installed models:

```bash
ollama list
```

Ollama's local API listens on:

```text
http://localhost:11434
```

You can check the model endpoint with:

```bash
curl http://localhost:11434/v1/models
```

Local Ollama requests do not require an API key.

---

## 4. Connect LuRAG to Ollama

LuRAG's default model URLs point to Docker Model Runner on port `12434`.

For a standard local Ollama installation, use port `11434` and the following endpoints:

| Setting | Ollama URL |
|---|---|
| Chat API | `http://localhost:11434/v1/chat/completions` |
| Embedding API | `http://localhost:11434/v1/embeddings` |

### Locate the configuration file

Launch LuRAG and enter:

```text
:config path
```

This displays the location of the configuration file.

Exit LuRAG using:

```text
:quit
```

Open the displayed `config.json` file in a text editor.

Under the `models` object, set the API URLs as follows:

```json
{
  "models": {
    "embedding": {
      "name": "",
      "api_url": "http://localhost:11434/v1/embeddings"
    },
    "chat": {
      "name": "",
      "api_url": "http://localhost:11434/v1/chat/completions"
    },
    "jev": {
      "name": "",
      "api_url": ""
    }
  }
}
```

**Replace only the existing `models` object. Keep the rest of `config.json` unchanged.**

Leave the model names blank for now. LuRAG will discover the installed models in the next step.

Save the file and launch LuRAG again.

### Why these endpoints work

LuRAG uses the OpenAI-compatible chat completions and embeddings interfaces provided by Ollama.

Official documentation:

- [Ollama OpenAI Compatibility](https://docs.ollama.com/api/openai-compatibility)
- [Ollama OpenAI-Compatible Embeddings](https://docs.ollama.com/api/openai-embeddings)

---

## 5. Discover and Select Models

At the LuRAG prompt, run:

```text
:model scan
:model list
```

`scan` checks the configured API server for available models.

`list` displays discovered model identifiers.

Select one model for each role using the exact names displayed by `:model list`:

```text
:model use chat <chat-model-name>
:model use embedding <embedding-model-name>
```

For example:

```text
:model use chat gemma3:4b
:model use embedding nomic-embed-text:latest
```

Use the actual model identifiers returned by your server. Tags such as `:latest` may be present.

Remember:

- **Chat** generates the final answer.
- **Embedding** converts document chunks and questions into vectors.

Use an embedding model for the embedding role, not a chat model.

Keep the same embedding model for indexing and subsequent searches. Changing the embedding model after indexing may require regenerating existing vectors.

---

## 6. Index Your First Document

LuRAG supports PDF and ZIM files.

To index a PDF into a database named `medical`:

```text
:index "/absolute/path/to/your-document.pdf" medical
```

Replace the example path with the actual file path.

Use quotation marks around paths containing spaces.

If you omit the database name:

```text
:index "/absolute/path/to/your-document.pdf"
```

LuRAG asks which database to use interactively.

To index a ZIM archive:

```text
:index "/absolute/path/to/archive.zim" reference_library
```

Indexing extracts and stores document text. It does not generate embeddings; that is the next step.

---

## 7. Generate Embeddings

After indexing, generate embeddings:

```text
:embed medical
```

This sends indexed document chunks to the configured embedding model and stores the returned vectors in the selected database.

Embedding generation is separate from indexing and can be resumed. If interrupted, run the same command again; already-created embeddings are skipped.

---

## 8. Ask Your First Question

Once indexing and embedding are complete, type a question directly at the prompt.

Do not put a colon before the question.

For example:

```text
What are the main causes of acute decompensated heart failure?
```

LuRAG searches the active chat's database and sends the retrieved passages to the selected chat model.

Answers are intended to be grounded in the indexed material. Always verify important claims against the original sources, especially in medical or other high-stakes contexts.

To display evidence sources after each answer:

```text
:mode verbose
```

To return to answer-only output:

```text
:mode normal
```

---

## 9. Useful Commands

### General help

```text
:help
```

For detailed help, append `help` to a command or subcommand:

```text
:db help
:db context help
:config help
:config answer-mode help
:ocr path help
```

Press **Tab** to complete commands, subcommands, database names, chat IDs, source names, and supported file paths.

### Databases

```text
:db list
:db use medical
:db info
:db find "heart failure"
:db context 6421 2
```

### Sources

```text
:source list
:source include "Reference.pdf"
:source exclude "Older edition.pdf"
:source reset
```

Source scope belongs to the active chat. Excluded sources are not used for retrieval.

### Chats

```text
:chat
:chat new cardiology
:chat history
:chat last
:chat rename cardiology-review
```

Chats are saved locally. Each chat retains its own database selection and source scope.

### Answer modes

```text
:config answer-mode medical
:config answer-mode general
```

These commands control the answer style.

### Output modes

```text
:mode normal
:mode verbose
:mode debug
```

| Mode | Output |
|---|---|
| Normal | Answer only |
| Verbose | Answer and evidence sources |
| Debug | Answer, sources, timing details, and diagnostic logging |

### Other commands

```text
:health
:config show
:config path
:reload
:clear
:quit
```

`:health` checks configured model endpoints and the selected database structure. It is a diagnostic check, not a complete inference test.

---

## 10. PDF OCR Setup

OCR is optional and disabled by default.

LuRAG can use Tesseract to extract text from scanned PDF pages when normal text extraction is insufficient.

You need:

- Tesseract OCR installed on your operating system.
- English language data (`eng.traineddata`).

See the separate [PDF OCR Setup Guide](docs/OCR_SETUP.md) for installation instructions and configuration.

Useful commands:

```text
:ocr check
:ocr status
:ocr on
:ocr off
```

OCR is performed during indexing when enabled. It does not replace the normal PDF text extraction process.

---

## 11. Ollama Compatibility Notes

- Ollama uses port `11434` by default. LuRAG's default URLs use port `12434`, so change both URLs as described above.
- Local Ollama requests do not need an API key.
- Both selected models must be downloaded before LuRAG can use them.
- LuRAG's model discovery checks common model-list endpoints, including `/v1/models` and `/api/tags`.
- LuRAG currently makes a best-effort `docker model unload` call after some model operations. This is Docker Model Runner-specific. With Ollama, it is not needed; if Docker Model Runner is not installed, the command may print a warning. This does not change the chat or embedding API request itself.
- Ollama controls the lifecycle of models served by Ollama. Use `ollama ps` to inspect currently loaded models.

---

## 12. Troubleshooting

### No models are discovered

1. Confirm that Ollama is running.
2. Run `ollama list` and confirm both models are installed.
3. Check that both URLs in `config.json` use port `11434` and the correct endpoint paths.
4. Restart LuRAG or run `:reload`.
5. Run `:model scan` again.

### A model is listed but LuRAG cannot find it

Use the exact model identifier shown by `:model list`, including its tag if present.

### Embedding fails

Check that:

- The embedding role points to an embedding model.
- The model is installed.
- The embedding URL ends in `/v1/embeddings`.

### Answers contain no useful evidence

Check that:

- The document was indexed into the active database.
- Embeddings were generated for that same database.
- The active chat has not excluded the source.

Useful commands:

```text
:db info
:source list
```

### Tesseract or OCR is unavailable

OCR is optional and disabled by default. Follow the [PDF OCR Setup Guide](docs/OCR_SETUP.md).

---

## 13. Data Location and Privacy

LuRAG stores its databases, chats, configuration, and input history locally under:

```text
~/LuRAG/
```

The directory typically contains:

```text
~/LuRAG/
├── config.json
├── identity.json
├── input_history
├── db/
├── chats/
├── logs/
└── exports/
```

If you configure a remote model API instead of a local runtime, questions and retrieved document context are sent to that server.

Debug logs may also contain query and diagnostic information.

Back up the `~/LuRAG/` directory before major maintenance or moving to another computer.

---

## 14. License

LuRAG is proprietary software developed by **Amir H. Ghafari**.

The software is provided under the **LuRAG Personal Non-Commercial License**.

Use is limited to personal, private, and non-commercial purposes. Commercial use, modification, redistribution, and resale are prohibited without prior written permission from the copyright holder, subject to applicable law.

See the included `LICENSE` file for the complete terms.

---

**LuRAG — A Local AI Assistant & Knowledge Base**  
**Developed by Amir H. Ghafari**
