# RGB Image Editor

Upload a photo, adjust its brightness and contrast, or edit its red, green, and blue channels individually. The React interface sends each transformation to a Flask API that processes the image with NumPy and Pillow. Download the edited result as a PNG. [Open the editor](https://rgb-image-processing.vercel.app)

## Try a channel experiment

Upload a colourful image and apply the red–blue swap preset. A red area should turn blue while a neutral grey area should look the same. Reset the image, then remove one channel to see how that changes the result. The [companion NumPy notebook](https://github.com/Parikshat-118/RGB-Image-Processing-basic-python-code) includes example outputs for these operations.

## Run locally

Use Python 3.11 in a virtual environment and Node.js with npm. From the repository root, start the image API.

```sh
cd backend
python -m pip install -r requirements.txt
python app.py
```

Create `frontend/.env.local` with the backend origin. The frontend appends `/api` itself.

```dotenv
REACT_APP_API_URL=http://localhost:5000
```

In a second terminal, starting from the repository root, run the editor.

```sh
cd frontend
npm ci
npm start
```

Open http://localhost:3000/. The [Flask routes](backend/app.py) handle image requests and the [React editor](frontend/src/components/ImageEditor.jsx) applies adjustments and exports the result.
