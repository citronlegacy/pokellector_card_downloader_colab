# Pokellector Card Downloader Colab App

> **Note:** A local (non-Colab) version of this app is also available here: [citronlegacy/pokellector_card_downloader](https://github.com/citronlegacy/pokellector_card_downloader)

Easily download all card art for a list of Pokémon from Pokellector using Google Colab. This app reads a list of Pokémon names from a file in your Google Drive, downloads all available card images for each Pokémon, and zips the results for easy download.

---

## Open in Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/citronlegacy/pokellector_card_downloader_colab/blob/main/pokemon_card_downloader_colab.ipynb)

---

## Features
- **Google Drive integration:** Read your Pokémon list and save results directly to your Drive.
- **Batch download:** Download all card art for every Pokémon in your list.
- **Automatic zipping:** Each Pokémon's card art is zipped for easy download.
- **Robust error handling:** Handles missing files, network errors, and malformed data gracefully.

---

## Usage Instructions

### 1. Open the App in Colab
Click the **Open in Colab** badge above, or [open the notebook directly](https://colab.research.google.com/github/citronlegacy/pokellector_card_downloader_colab/blob/main/pokemon_card_downloader_colab.ipynb).

### 2. Mount Your Google Drive
Run the first cell to connect your Google Drive. This is required to read your Pokémon list and save the results.

### 3. Prepare Your Pokémon List
- Create a file named `data.txt` in your Google Drive (default location: `MyDrive/data/data.txt`).
- Each line should contain a Pokémon name. You can use semicolons to separate multiple names on a line.
  
  **Example:**
  ```
  Pikachu
  Bulbasaur;Charmander
  Eevee
  ```

### 4. Configure Paths (Optional)
- You can change the input file path and output folders in the configuration cell if needed.
- By default, output zips are saved to `/content/zips` in Colab, but you can set this to a folder in your Drive.

### 5. Run All Cells
- Run each cell in order. The app will:
  1. Wait for your `data.txt` file to appear
  2. Download all card art for each Pokémon
  3. Zip each Pokémon's images
  4. Save the zips to your chosen output folder

### 6. Download Your Results
- After processing, find your zipped card art in the output folder (e.g., `/content/zips` or your Drive).
- Download the zip files to your computer as needed.

---

## Troubleshooting
- **File not found:** Make sure your `data.txt` is in the correct Drive location and the path matches the configuration.
- **No cards found:** Check for typos in Pokémon names.
- **Colab disconnects:** For large lists, Colab may time out. Try processing in smaller batches.

---

## Repository
- GitHub: [citronlegacy/pokellector_card_downloader_colab](https://github.com/citronlegacy/pokellector_card_downloader_colab)

---

## License
MIT License
