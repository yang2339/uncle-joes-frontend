# Uncle Joe's Coffee Company - Frontend

This is the customer-facing frontend for Uncle Joe's Coffee Company, built with Vue.js.

## Features
- **Browse Menu**: Dynamic menu with category filtering and search.
- **Find Locations**: Search for store locations with amenity filters and store hours.
- **Member Dashboard**: Profile details, points balance, and order history with line items.
- **Coffee Club Rewards**: Coffee Club points tracking.

## API Integration
- **Base URL**: `https://uncle-joes-api-505883238808.us-central1.run.app`
- **Endpoints Used**:
  - `GET /menu`: Fetches all coffee and food items.
  - `GET /locations`: Fetches all store locations.
  - `POST /login`: Member authentication.
  - `GET /members/{id}`: Detailed member profile.
  - `GET /members/{id}/orders`: Member order history with line items.
  - `GET /members/{id}/points`: Coffee Club points balance.

## Member Access (Test Account)
- **Email**: `haley.campbell@fakegmail.com`
- **Password**: `Coffee123!`

## Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open `http://localhost:3000` in your browser.

## Deployment to Google Cloud Run

This project is configured for easy deployment to Google Cloud Run using the included `Dockerfile` and `nginx.conf`.

1. **Build the Docker Image**:
   ```bash
   docker build -t gcr.io/[PROJECT_ID]/uncle-joes-coffee .
   ```

2. **Push the Image**:
   ```bash
   docker push gcr.io/[PROJECT_ID]/uncle-joes-coffee
   ```

3. **Deploy to Cloud Run**:
   ```bash
   gcloud run deploy uncle-joes-coffee \
     --image gcr.io/[PROJECT_ID]/uncle-joes-coffee \
     --platform managed \
     --region us-central1 \
     --allow-unauthenticated
   ```

*Note: The Nginx configuration is set to listen on port 8080, which is the standard port for Cloud Run.*

## Data Note
All menu and location data is fetched live from the deployed API. No records are hardcoded in the frontend.
