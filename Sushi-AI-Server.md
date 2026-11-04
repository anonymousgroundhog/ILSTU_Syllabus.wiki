# ILSTU AI Server Connecting Instructions

1. Login to the following portal:

   a. [http://sushi.it.ilstu.edu:8080](http://sushi.it.ilstu.edu:8080/) 

   b. (Note – they will need to be inside ISU’s network – via VPN if off campus)

   c. Click on `sign up` and register with your ILSTU email. Your account will be `Pending`. Dr. Zhdanov will need to approve your account.

2. Create your own API key and how to connect:

   a. Settings -> Account and find the `API Keys` section

   b. Copy the API key – this is uniquely assigned to each user.

3. The researcher now uses the API key to run API calls directly against the host:

   a. Use the API key with any OpenAI-compatible client software, similar to this:

      i. curl -H "Authorization: Bearer `YOUR_API_KEY` [http://sushi.it.ilstu.edu:8080/api/models](http://sushi.it.ilstu.edu:8080/api/models) 

      ii. https://docs.openwebui.com/getting-started/api-endpoints/

# Openweb UI Documentation
[Documentation Link](https://docs.openwebui.com/features/chat-conversations/chat-features/code-execution/python/)

# Python Examples

Full, runnable examples live in the [`sushi_ai_examples`](https://github.com/anonymousgroundhog/ILSTU_Syllabus/tree/IT_360/sushi_ai_examples) directory:

| Script | What it does |
|--------|--------------|
| `send_text.py` | Send a text prompt and print the reply |
| `send_image.py` | Send a PNG image and a question, print the reply |
| `send_text_file.py` | Send a text file and a question, print the reply |

Sample input files are in `sushi_ai_examples/example_files/`.

## Setup

```bash
pip install requests
```

**Never hard-code your API key in a script.** Store it in an environment variable, or let the scripts prompt you for it:

```bash
export SUSHI_API_KEY="sk-..."          # Linux/macOS
$env:SUSHI_API_KEY = "sk-..."          # Windows PowerShell
```

All examples use this common setup:

```python
import base64, os
import requests

BASE_URL = "http://sushi.it.ilstu.edu:8080"
API_KEY = os.environ.get("SUSHI_API_KEY") or input("Sushi API key: ")
HEADERS = {"Authorization": f"Bearer {API_KEY}"}
```

## 1. Send text and get a response

The server provides an OpenAI-compatible endpoint at `/api/chat/completions`.

```python
resp = requests.post(
    f"{BASE_URL}/api/chat/completions",
    headers=HEADERS,
    json={
        "model": "llama3.1:latest",
        "messages": [{"role": "user", "content": "In one sentence, what is digital forensics?"}],
    },
    timeout=300,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

## 2. Send a PNG image and get a response

Base64-encode the image and send it as an `image_url` content part. You need a **vision** model (`llama3.2-vision:latest`, `gemma3:latest`, `qwen3-vl:235b`), because `llama3.1` is text-only.

```python
with open("example_files/sample_image.png", "rb") as f:
    b64 = base64.b64encode(f.read()).decode("ascii")

resp = requests.post(
    f"{BASE_URL}/api/chat/completions",
    headers=HEADERS,
    json={
        "model": "llama3.2-vision:latest",
        "messages": [{
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe this image. What text does it contain?"},
                {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{b64}"}},
            ],
        }],
    },
    timeout=300,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

## 3. Send a text file and get a response

**Option A: inline.** Read the file and put its contents in the prompt. This is the simplest option, and the model sees the whole file.

```python
with open("example_files/sample_log.txt", encoding="utf-8") as f:
    log = f.read()

resp = requests.post(
    f"{BASE_URL}/api/chat/completions",
    headers=HEADERS,
    json={
        "model": "llama3.1:latest",
        "messages": [{"role": "user", "content": f"Summarize this log and list suspicious events:\n\n{log}"}],
    },
    timeout=300,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

**Option B: upload.** Upload the file to Open WebUI, then attach it to the chat by its id. The server indexes the file and passes the relevant parts to the model.

```python
with open("example_files/sample_log.txt", "rb") as f:
    up = requests.post(
        f"{BASE_URL}/api/v1/files/",
        headers={**HEADERS, "Accept": "application/json"},
        files={"file": ("sample_log.txt", f, "text/plain")},
        timeout=300,
    )
up.raise_for_status()
file_id = up.json()["id"]

resp = requests.post(
    f"{BASE_URL}/api/chat/completions",
    headers=HEADERS,
    json={
        "model": "llama3.1:latest",
        "messages": [{"role": "user", "content": "Summarize this log and list suspicious events."}],
        "files": [{"type": "file", "id": file_id}],
    },
    timeout=300,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

Uploaded files stay in your account. Delete one with `requests.delete(f"{BASE_URL}/api/v1/files/{file_id}", headers=HEADERS)`.

## Running the example scripts

```bash
cd sushi_ai_examples
pip install -r requirements.txt
python send_text.py "Explain file carving in two sentences."
python send_image.py                       # uses example_files/sample_image.png
python send_text_file.py                   # inline method
python send_text_file.py --method upload   # upload method
```

Every script accepts `--model <name>` to choose a different model.
