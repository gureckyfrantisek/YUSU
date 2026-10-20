## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
Invoke-WebRequest https://github.com/cgohlke/geospatial-wheels/releases/download/v2026.8.20/gdal-3.13.3-cp312-cp312-win_amd64.whl -OutFile $HOME\Downloads\gdal-3.13.3-cp312-cp312-win_amd64.whl
python -m pip install $HOME\Downloads\gdal-3.13.3-cp312-cp312-win_amd64.whl
python -m pip install -r requirements.txt
```
