# Rembg API

A tiny, self-hosted REST API that removes the background from any image.
Send a picture, get back a transparent PNG.

Built with [Flask](https://flask.palletsprojects.com/) and [rembg](https://github.com/danielgatis/rembg). Runs anywhere Docker runs, with no API keys, no third-party service, and no per-image fees.

| Input (`example/animal-1.jpg`) | Output (transparent PNG) |
| :---: | :---: |
| <img src="example/animal-1.jpg" width="380" alt="Original photo of a white tiger"> | <img src="example/animal-1-output.png" width="380" alt="Same tiger with the background removed"> |

---

## Contents

- [Why use this?](#why-use-this)
- [Quick start (Docker)](#quick-start-docker)
- [Run without Docker](#run-without-docker)
- [Usage examples](#usage-examples)
- [API reference](#api-reference)
- [Good to know](#good-to-know)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Why use this?

- **One endpoint, one job:** `POST` an image to `/remove-bg` and get a PNG with an alpha channel back.
- **Private:** images are processed on your own machine or server and are never sent to anyone else.
- **Free:** rembg's open-source AI model does the work. You don't need a paid background-removal API.
- **Language-agnostic:** call it from a web app, mobile backend, script, or no-code tool that can send an HTTP request.
- **Dockerized:** you can deploy it with one `docker run` command.

## Quick start (Docker)

```sh
git clone https://github.com/kenn2799/rembg-api
cd rembg-api
docker build -t rembg-api .
docker run -d -p 5000:5000 --name rembg-api rembg-api
```

Check that it's up:

```sh
curl http://localhost:5000/
# Rembg API is running.
```

Remove a background:

```sh
curl -F "file=@example/animal-1.jpg" http://localhost:5000/remove-bg -o output.png
```

> **The first start is slow.** When the app starts for the first time, rembg downloads its AI model (about 170 MB) before the API begins answering. Later starts skip the download. To keep the model when the container is recreated, mount a volume for it:
>
> ```sh
> docker run -d -p 5000:5000 -v rembg-models:/root/.u2net --name rembg-api rembg-api
> ```

## Run without Docker

You need **Python 3.12**. The pinned dependencies (such as `numpy==1.26`) do not install on newer Python versions.

```sh
git clone https://github.com/kenn2799/rembg-api
cd rembg-api

python3.12 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python app.py
```

The API listens on `http://0.0.0.0:5000`.

## Usage examples

### cURL

```sh
curl -X POST -F "file=@photo.jpg" http://localhost:5000/remove-bg -o photo-no-bg.png
```

### Python (`requests`)

```python
import requests

with open("photo.jpg", "rb") as f:
    resp = requests.post("http://localhost:5000/remove-bg", files={"file": f}, timeout=300)

resp.raise_for_status()
with open("photo-no-bg.png", "wb") as out:
    out.write(resp.content)
```

### JavaScript (browser or Node 18+)

```js
const form = new FormData();
form.append("file", fileInput.files[0]); // in Node, use a Blob or File instead

const res = await fetch("http://localhost:5000/remove-bg", { method: "POST", body: form });
if (!res.ok) throw new Error((await res.json()).error);

const blob = await res.blob();               // image/png
document.querySelector("img").src = URL.createObjectURL(blob);
```

> To call the API from a web page on a different origin, you need to add CORS support, for example with [`flask-cors`](https://flask-cors.readthedocs.io/).

### Plain HTML form

```html
<form action="http://localhost:5000/remove-bg" method="post" enctype="multipart/form-data">
  <input type="file" name="file" accept="image/*" required>
  <button type="submit">Remove background</button>
</form>
```

## API reference

### `GET /`

This is a health check.

| Status | Body |
| --- | --- |
| `200` | `Rembg API is running.` |

### `POST /remove-bg`

This endpoint removes the background from an uploaded image.

**Request:** `multipart/form-data`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | The image to process. Any format Pillow can open works, including JPEG, PNG, WebP, BMP and TIFF. |

**Responses**

| Status | Content-Type | Body | When |
| --- | --- | --- | --- |
| `200` | `image/png` | The image with a transparent background | Success |
| `400` | `application/json` | `{"error": "No file part"}` | The `file` field is missing |
| `400` | `application/json` | `{"error": "No selected file"}` | `file` was sent with an empty filename |
| `500` | `application/json` | `{"error": "<message>"}` | The image could not be read or processed |

The output always has the same width and height as the input, and it is always a PNG, whatever the input format.

## Good to know

- **Performance:** the model is loaded once at startup and reused for every request. Processing runs on the CPU, so speed depends on image size and on your hardware. On a 4-core machine, the 1000×667 example image takes about half a second. Resize very large images before you send them.
- **Development server:** `python app.py` uses Flask's built-in server, which is fine for personal or internal use. For production, run a WSGI server such as Gunicorn with a long timeout:
  ```sh
  pip install gunicorn
  gunicorn -w 2 -t 300 -b 0.0.0.0:5000 app:app
  ```
- **No authentication or upload limit:** anyone who can reach the port can use it. Do not expose it to the public internet as-is. Put it behind a reverse proxy, an API key check, or a private network. You can cap uploads with Flask's [`MAX_CONTENT_LENGTH`](https://flask.palletsprojects.com/en/latest/config/#MAX_CONTENT_LENGTH).
- **Model:** this API uses the `u2net` model. rembg supports other models (for example `isnet-general-use`, `u2net_human_seg` and `birefnet-general`). To change the model, edit the `new_session("u2net")` line in `app.py`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The API doesn't answer right after the first start | The model is still downloading. Watch `docker logs rembg-api` and wait for it to finish. |
| `pip install` fails on `numpy` / `numba` | Use Python 3.12, or use Docker. |
| `500` with `cannot identify image file` | The uploaded file is not a valid image. |
| The container exits or is killed while processing | Give Docker more memory. About 2 GB is a comfortable minimum. |
| The browser shows a CORS error | Add `flask-cors` (see [JavaScript](#javascript-browser-or-node-18)). |

## Project structure

```
rembg-api/
├── app.py              # Flask app with the / and /remove-bg routes
├── requirements.txt    # Pinned Python dependencies
├── Dockerfile          # python:3.12-slim image that runs app.py on port 5000
└── example/
    ├── animal-1.jpg         # Sample input
    └── animal-1-output.png  # Sample output
```

## Contributing

Issues and pull requests are welcome. Ideas that would make this more useful:

- Choose the model per request (`?model=isnet-general-use`)
- Return only the mask, or put a solid background color behind the subject
- Add optional API-key authentication and upload size limits
- Add a Gunicorn-based production Dockerfile
- Add tests and a GitHub Actions workflow

## Credits

- [rembg](https://github.com/danielgatis/rembg) by Daniel Gatis provides the background-removal engine.
- [U²-Net](https://github.com/xuebinqin/U-2-Net) is the default segmentation model.
- [Flask](https://flask.palletsprojects.com/) is the web framework.

## License

This project is released under the [MIT License](LICENSE). rembg is also MIT-licensed.
