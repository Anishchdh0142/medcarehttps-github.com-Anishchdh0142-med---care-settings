# MEDCARE

## Run locally

The frontend is a static site, and the API runs separately. Start each in its
own terminal from the repository root.

1. Start the frontend:

   ```bash
   python3 -m http.server 8000
   ```

   Open [http://localhost:8000](http://localhost:8000).

2. Install and start the API:

   ```bash
   cd backend
   npm install
   npm start
   ```

   The API listens on port 3000. Its interactive documentation is available at
   [http://localhost:3000/api-docs](http://localhost:3000/api-docs).

The backend currently uses sample data for drug-interaction checks and mock
prescription OCR. It is for demonstration purposes and is not medical advice.
