# Categorized Cloud Data Manager

A lightweight web application built with **Python**, **Streamlit**, and **Cloudinary** for organizing, uploading, and visually browsing cloud-hosted files.

Instead of manually sorting files in a cloud console or maintaining a separate database to track file metadata, this app uses Cloudinary's folder hierarchy as both the storage layer and the catalog. You pick a category, upload one or more files, and browse everything through a clean visual card grid with auto-generated previews.

---

## What It Does

The app is split into two main views:

1. **Upload Data**
   - Select a category (`General`, `Educational`, `College`, `Job`, or `Personal`) and upload one or multiple files at once.
   - Before any file leaves your machine, the app checks its size against Cloudinary's upload limits and skips oversized files with a clear error message.
   - Valid files are uploaded into an isolated folder path (`Capstone_Cloud_Manager/<Category>`) using Cloudinary's automatic resource detection (`resource_type="auto"`), and the upload form resets automatically once complete.

2. **Data Catalog**
   - Filter by a specific category or view `All` recent uploads.
   - Fetches assets directly from Cloudinary using prefix-based folder queries—no local database or cache file is required.
   - Sorts files newest-first and renders them in a 3-column card grid showing clickable thumbnails, file sizes (MB), and upload timestamps.

---

## How It Works

```text
User (Streamlit UI)
  │
  ├── Upload Tab ──▶ Validate File Type & Size ──▶ Upload to Capstone_Cloud_Manager/<Category>
  │
  └── Catalog Tab ──▶ Query Cloudinary by Folder Prefix ──▶ Sort Newest First
                                                                  │
                                                                  ▼
                                                 Generate Thumbnails & Direct Links
                                                 (Images, PDFs, Videos, Raw Fallback)
                                                                  │
                                                                  ▼
                                                     Render 3-Column Visual Grid
```

### Scoped Cloud Folder Layout

All uploads are sandboxed under a single root folder so they never mix with other assets in your Cloudinary account:

```text
Capstone_Cloud_Manager/
├── General/
├── Educational/
├── College/
├── Job/
└── Personal/
```

### Supported File Limits & Preview Handling

| File Type | Extensions Checked | Max Size Enforced | Catalog Display |
| :--- | :--- | :--- | :--- |
| **Images** | `png`, `jpg`, `jpeg`, `gif`, `webp`, `bmp` | 10 MB | 400px thumbnail card; clicks open full image in a new tab |
| **Videos** | `mp4`, `mov`, `webm`, `ogg` | 100 MB | 400px JPG video frame preview; clicks open video in a new tab |
| **PDFs** | `pdf` | 10 MB | 400px JPG page thumbnail; clicks open direct PDF link in a new tab |
| **Other / Raw Files** | Any other extension (e.g., `.txt`, `.docx`) | 10 MB | Direct download/open link when no visual preview is available |

---

## Tech Stack

- **Frontend & App Framework:** [Streamlit](https://streamlit.io/) (`1.33.0`) with custom CSS for card layouts and styling
- **Cloud Storage & Media Processing:** [Cloudinary Python SDK](https://cloudinary.com/documentation/python_integration) (`1.39.0`)
- **Configuration Management:** [python-dotenv](https://pypi.org/project/python-dotenv/) (`1.0.1`)
- **Language:** Python 3

---

## Project Structure

```text
cloud-data-manager/
├── app.py              # Main Streamlit application (UI, upload validation, Cloudinary API queries)
├── requirements.txt    # Pinned Python dependencies
├── .env.example        # Template for required Cloudinary environment variables
├── .gitignore          # Excludes local secrets (.env), virtual environments, and cache files
└── README.md           # Project documentation
```

---

## Getting Started

### Prerequisites

- Python 3.8 or higher
- A free [Cloudinary](https://cloudinary.com/) account (to obtain your Cloud Name, API Key, and API Secret)

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vivek06Jaiswal/Cloud-Data-Manager.git
   cd Cloud-Data-Manager
   ```

2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate        # macOS / Linux
   # venv\Scripts\activate         # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Copy the template file and fill in your Cloudinary credentials from the Cloudinary dashboard:
   ```bash
   cp .env.example .env
   ```

   Edit `.env`:
   ```env
   CLOUDINARY_CLOUD_NAME=your_cloud_name_here
   CLOUDINARY_API_KEY=your_api_key_here
   CLOUDINARY_API_SECRET=your_api_secret_key_here
   ```

5. **Run the application**
   ```bash
   streamlit run app.py
   ```

   Streamlit will start a local server (typically at `http://localhost:8501`) and open the dashboard in your browser.

---

## Notes & Current Scope

- **Query limits:** Selecting `All` in the Data Catalog fetches the **6 most recent** uploads across all categories to keep the overview fast; selecting an individual category fetches up to **50** assets.
- **Categories:** The five categories (`General`, `Educational`, `College`, `Job`, `Personal`) are defined in `app.py` and can be customized by editing the `CATEGORIES` list.
- **Read/Upload focus:** The current version supports categorized uploading, filtering, and previewing; file deletion, renaming, and search are not yet implemented.
