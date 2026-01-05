# Scalable Image Import System

## 🚀 Live Demo
**Frontend URL:** [http://your-load-balancer-url](http://your-load-balancer-url) (Replace with actual deployment URL)
**API URL:** [http://your-api-url](http://your-api-url)

## 📖 Overview
This project is a scalable, microservices-based backend system designed to import images from cloud sources (Google Drive, Dropbox) into AWS S3, while persisting metadata in PostgreSQL. It features an asynchronous worker architecture to handle large-scale imports efficiently.

## 🏗 Architecture
The system follows a multi-service architecture:

1.  **API Gateway (Flask)**:
    *   Exposes endpoints for triggering imports and retrieving image data.
    *   Offloads heavy lifting to the worker queue (Celery).
    *   Stateless and horizontally scalable.

2.  **Worker Service (Celery)**:
    *   Consumes tasks from Redis queue.
    *   Handles file fetching from Google Drive/Dropbox.
    *   Streams downloads and uploads to S3 (low memory footprint).
    *   Saves metadata to PostgreSQL.
    *   Independently scalable based on queue depth.

3.  **Frontend (React)**:
    *   Simple UI to trigger imports and view results.

4.  **Infrastructure**:
    *   **PostgreSQL**: Relational database for metadata.
    *   **Redis**: Message broker for task queue.
    *   **AWS S3**: Object storage for images.

## ⚙️ Setup Instructions

### Prerequisites
*   Docker & Docker Compose
*   AWS Account (S3 Bucket & Credentials)
*   Google Cloud Project (for Drive API)
*   Dropbox App (for API Token)

### Local Development
1.  **Clone the repository:**
    ```bash
    git clone <repo-url>
    cd image-import-system
    ```

2.  **Configure Environment:**
    Copy `.env.example` to `.env` and fill in your credentials.
    ```bash
    cp .env.example .env
    ```
    *   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET_NAME`: Required for storage.
    *   `GOOGLE_APPLICATION_CREDENTIALS`: Path to your service account JSON (mapped in docker-compose) or `GOOGLE_API_KEY`.
    *   `DROPBOX_ACCESS_TOKEN`: Required for Dropbox support.

3.  **Run with Docker Compose:**
    ```bash
    docker-compose up --build
    ```

4.  **Access the Application:**
    *   Frontend: `http://localhost:3000`
    *   API: `http://localhost:5000`

## 🔌 API Documentation

### 1. Import from Google Drive
*   **Endpoint:** `POST /import/google-drive`
*   **Body:**
    ```json
    {
      "folder_url": "https://drive.google.com/drive/folders/..."
    }
    ```
*   **Response:** `202 Accepted` with `task_id`.

### 2. Import from Dropbox
*   **Endpoint:** `POST /import/dropbox`
*   **Body:**
    ```json
    {
      "folder_url": "https://www.dropbox.com/sh/..."
    }
    ```
*   **Response:** `202 Accepted` with `task_id`.

### 3. Get Images
*   **Endpoint:** `GET /images`
*   **Query Params:**
    *   `source`: Filter by source (e.g., `google_drive`, `dropbox`)
*   **Response:**
    ```json
    {
      "images": [
        {
          "id": 1,
          "name": "photo.jpg",
          "storage_path": "https://s3.amazonaws.com/...",
          "source": "google_drive",
          "size": 102400
          ...
        }
      ],
      "count": 1
    }
    ```

## ⚖️ Scalability & Performance
*   **Asynchronous Processing:** Long-running imports are handled by background workers, preventing API blocking.
*   **Streaming Uploads:** Files are streamed directly from source to S3 using minimal memory (`BytesIO`), allowing handling of large files without OOM errors.
*   **Horizontal Scaling:**
    *   API Gateway can be scaled behind a load balancer.
    *   Worker nodes can be increased (`docker-compose scale worker=5`) to process the Redis queue faster during high load.

## ✅ Completed Requirements
*   [x] Multi-service architecture (Dockerized).
*   [x] Google Drive Import.
*   [x] Metadata storage in SQL.
*   [x] AWS S3 Integration.
*   [x] **Bonus**: Dropbox Import.
*   [x] **Bonus**: Source Filtering API.
