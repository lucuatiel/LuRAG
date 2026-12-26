# LuRAG 1.0.0

**A Local AI Assistant & Knowledge Base**  
**Developed by Amir H. Ghafari**

LuRAG is a command-line AI assistant and local knowledge base. It indexes PDF documents and ZIM archives, retrieves relevant passages using full-text and embedding-based search, and sends the selected context to a chat model through a local API.

LuRAG is distributed as a ready-to-use application. **This repository provides prebuilt releases; building LuRAG from source is not part of the end-user installation process.**

## Features

- Index PDF documents and ZIM archives.
- Search indexed material using lexical and vector retrieval.
- Generate answers using a locally running chat model.
- Keep databases, chats, configuration, and history on your computer.
- Optionally use Tesseract OCR to extract text from scanned PDF pages.
- Manage multiple databases, chats, and source scopes from the command line.

## Requirements

Before using LuRAG, you need:

- A supported release of LuRAG for your operating system.
- [Docker Desktop](https://docs.docker.com/desktop/) or [Docker Engine](https://docs.docker.com/engine/install/) with [Docker Model Runner](https://docs.docker.com/ai/model-runner/) enabled.
- One chat model and one embedding model downloaded through Docker Model Runner.
- A PDF or ZIM file you want to index.

LuRAG does not include Docker, model weights, or model runtimes. Model downloads can be large and require an internet connection. Once downloaded, models are stored locally by Docker Model Runner.

## 1. Install and enable Docker Model Runner

### Docker Desktop (Windows and macOS)

1. Install and start [Docker Desktop](https://docs.docker.com/desktop/).
2. Open Docker Desktop settings and go to **AI**.
3. Enable **Docker Model Runner**.
4. Enable **Host-side TCP support** so LuRAG can connect to the local API at `localhost:12434`.
5. Apply the settings and make sure Docker Desktop is running.

The exact settings layout may vary by Docker Desktop version. See Docker's [Docker Model Runner setup guide](https://docs.docker.com/ai/model-runner/get-started/).

### Docker Engine (Linux)

Install Docker Engine using Docker's official instructions for your Linux distribution. Then install the Docker Model Runner plugin on Debian/Ubuntu:

```bash
sudo apt-get update
sudo apt-get install docker-model-plugin
```

For RPM-based distributions, consult Docker's [setup guide](https://docs.docker.com/ai/model-runner/get-started/).

Verify that Docker Model Runner is available:

```bash
docker model version
docker model status
```

For Docker Engine, host TCP access is enabled by default on port `12434`.

## 2. Download the required models

LuRAG requires two different models:

- **Chat model:** generates the answer.
- **Embedding model:** converts document passages and questions into vectors for semantic retrieval.

For example, you can download a chat model and an embedding model with:

```bash
docker model pull ai/smollm2
docker model pull ai/nomic-embed-text-v1.5
```

These are example models, not mandatory choices. Select models that fit your computer's RAM/VRAM and performance requirements. You can search for available models in Docker Desktop or use Docker's model catalog.

List the models downloaded on your computer:

```bash
docker model list
```

Keep the full model identifiers shown by Docker Model Runner. LuRAG will use those identifiers when selecting models.

## 3. Download and launch LuRAG

1. Open the **Releases** section of this repository.
2. Download the latest LuRAG package available for your operating system.
3. Extract the downloaded archive if it is packaged as a ZIP or another archive.
4. Launch the included LuRAG application using the instructions supplied with that release.

You do not need to install Python, create a virtual environment, download the source code, or build the application to use a prebuilt release.

## 4. Connect LuRAG to Docker Model Runner

LuRAG communicates with Docker Model Runner through its OpenAI-compatible API. For a local host installation, the API is normally available at `http://localhost:12434`.

On first launch, LuRAG creates its configuration and data directory under:

```text
~/LuRAG/
```

The directory contains the configuration file, databases, chats, logs, and other local application data.

To locate the configuration file, run this command inside LuRAG:

```text
:config path
```

Exit LuRAG, open the displayed `config.json` file in a text editor, and make sure the `models` section uses these Docker Model Runner endpoints:

```json
{
  "models": {
    "embedding": {
      "name": "",
      "api_url": "http://localhost:12434/engines/v1/embeddings"
    },
    "chat": {
      "name": "",
      "api_url": "http://localhost:12434/engines/v1/chat/completions"
    },
    "jev": {
      "name": "",
      "api_url": ""
    }
  }
}
```

**Replace only the existing `models` object. Keep the rest of `config.json` unchanged.** Leave the model names blank for now. The endpoint paths above are Docker Model Runner's documented OpenAI-compatible API paths. No API key is required for a local Docker Model Runner instance.

Save the file and launch LuRAG again.

## 5. Discover and select your models

At the LuRAG prompt, run:

```text
:model scan
:model list
```

LuRAG checks the configured API server and displays the model identifiers it discovers. Select one chat model and one embedding model using the exact identifiers shown by `:model list`:

```text
:model use chat <chat-model-name>
:model use embedding <embedding-model-name>
```

For example, if you downloaded the example models above and those exact identifiers appear in the list:

```text
:model use chat ai/smollm2
:model use embedding ai/nomic-embed-text-v1.5
```

The model names are saved in the configuration file. Use an embedding model for the embedding role, not a chat model.

## 6. Index a PDF or ZIM archive

LuRAG supports PDF documents and ZIM archives.

To index a PDF into a database named `medical`:

```text
:index "/absolute/path/to/your-document.pdf" medical
```

To index a ZIM archive:

```text
:index "/absolute/path/to/archive.zim" reference_library
```

Replace the example paths with the actual file paths on your computer. Use quotation marks around paths containing spaces.

Indexing extracts and stores document text. It does not generate embeddings; that is a separate step.

## 7. Generate embeddings

After indexing, generate embeddings for the database:

```text
:embed medical
```

Replace `medical` with the database name you used. Embedding can be resumed: if the operation is interrupted, run the same command again. Existing embeddings are skipped.

Use the same embedding model for indexing and subsequent searches. If you change the embedding model later, previously generated vectors may need to be regenerated.

## 8. Ask questions

Once indexing and embedding are complete, type your question directly at the LuRAG prompt. Do not put a colon before a question.

Example:

```text
What are the main causes of acute decompensated heart failure?
```

LuRAG searches the active chat's selected database and sends the retrieved passages to the chat model. Answers are intended to be grounded in the indexed material. Always verify important information against the original documents, especially for medical or other high-stakes topics. LuRAG is an information and study aid, not a substitute for professional medical judgment.

To display evidence sources after each answer:

```text
:mode verbose
```

To return to answer-only output:

```text
:mode normal
```

## 9. Optional PDF OCR

Ordinary PDF text extraction works without OCR. For scanned PDFs or pages that contain images instead of selectable text, LuRAG can optionally use the external Tesseract OCR engine.

OCR is **off by default**. Install Tesseract and English language data for your operating system, then enable OCR inside LuRAG:

```text
:ocr check
:ocr on
```

Useful OCR commands:

```text
:ocr status
:ocr check
:ocr on
:ocr off
:ocr path executable <path|auto>
:ocr path tessdata <directory|auto>
```

OCR is performed during PDF indexing; it is not kept running in the background. LuRAG currently configures English (`eng`) as its OCR language by default.

See the [OCR setup guide](docs/OCR_SETUP.md) for platform-specific installation instructions and troubleshooting.

## 10. Useful commands

### Help and completion

```text
:help
:db help
:config help
:ocr help
```

Press **Tab** to complete commands, subcommands, database names, chat IDs, source names, and supported file paths.

### Databases and sources

```text
:db list
:db use medical
:db info
:db find "heart failure"
:source list
:source include "Reference.pdf"
:source exclude "Older edition.pdf"
:source reset
```

Source scope belongs to the active chat. `include` restricts retrieval to selected sources; `exclude` removes selected sources. Exclude takes precedence. `reset` clears both restrictions.

### Chats

```text
:chat
:chat new cardiology
:chat history
:chat last
:chat rename cardiology-review
```

Chats are saved locally. Each chat retains its database selection and source scope.

### Configuration and diagnostics

```text
:health
:config show
:config path
:reload
:quit
```

`:health` checks the configured model endpoints and selected database structure. It is a diagnostic check, not a complete inference test. Indexing, embedding, and asking a first question provide a practical end-to-end check.

## Troubleshooting

### Docker Model Runner is unavailable

- Make sure Docker Desktop or Docker Engine is running.
- Confirm Docker Model Runner is enabled or installed.
- Run `docker model status` and `docker model version`.
- On Docker Desktop, make sure host-side TCP support is enabled.
- Confirm that the API is reachable at `http://localhost:12434`.

### No models are discovered

- Run `docker model list` and confirm that both models are downloaded.
- Check that both LuRAG API URLs use port `12434` and the `/engines/v1/` endpoint paths shown above.
- Run `:reload`, then `:model scan` and `:model list` again.

### A model is listed but LuRAG cannot select it

Use the exact model identifier shown by `:model list`, including its namespace and tag if present.

### Embedding fails

- Confirm that the embedding role points to an embedding model.
- Confirm that the model is downloaded and available in `docker model list`.
- Check that the embedding URL ends in `/engines/v1/embeddings`.

### Answers contain little or no useful evidence

- Run `:db info` and confirm that the document was indexed into the active database.
- Confirm that embeddings were generated for that same database.
- Run `:source list` and check whether the active chat has excluded the source.
- Use `:mode verbose` to inspect the retrieved evidence.

### OCR is unavailable

OCR is optional and disabled by default. Install Tesseract with English language data, then run `:ocr check`. See the [OCR setup guide](docs/OCR_SETUP.md).

## Data location and privacy

LuRAG stores its databases, chats, configuration, input history, and logs locally under `~/LuRAG/`. Back up this directory before major maintenance or moving to another computer.

When using a local Docker Model Runner instance, model inference runs on your computer. Documents and questions are sent to the configured model API endpoint. Do not expose Docker Model Runner's unauthenticated API port to untrusted networks; keep it limited to trusted local access. If you change LuRAG to use a remote API endpoint, your questions and retrieved document context will be sent to that remote service.

## License

LuRAG is proprietary software. Use is permitted only under the **LuRAG Personal Non-Commercial License** included with the release. Personal, private, non-commercial use is permitted; commercial use, redistribution, resale, and modification require prior written permission from the copyright holder.

Third-party components remain subject to their respective licenses. The LuRAG license does not replace or override those terms.

## Credits

**LuRAG — A Local AI Assistant & Knowledge Base**  
Developed by **Amir H. Ghafari**.
