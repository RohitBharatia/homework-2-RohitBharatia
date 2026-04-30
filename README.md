# Template Matching Streamlit App

This is a streamlit app built for assignment 2 for the Image analysis Course in the Bioinformatics and Computational Biology Masters Programme at Universität Bern.
It aims to provide an interactive GUI that can either use the preloaded files and templates or a new template and photo for students to explore template matching using Normalized Cross Correlation(NCC).

### Overview

- Choose between pre-existing Photos and templates or upload your own pair. 
- Observe the Heatmap generated showing the best fit 'matched' area of the photo from the template. 
- Observe the area matched directly on the image.

The app also includes an explaination of the notation and implementation of NCC. 

### Running the program locally
##### Clone the repository
```bash
git clone git@github.com:RohitBharatia/homework-2-RohitBharatia.git
cd ./template-matching
```
##### Setup environment
The project uses uv for package management. If you don't have a local installation of uv run:
```bash
curl -sSf https://install.astral.sh/uv | sh
```
or alternatively for windows:
```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
Additional documentation can be found at : https://docs.astral.sh/uv/getting-started/installation/

```bash
uv sync
```
### Launching the app
Run:
```bash
python -m streamlit run app.py
```
