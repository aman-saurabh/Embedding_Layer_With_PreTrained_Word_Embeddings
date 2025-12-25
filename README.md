## Command to Generate Virtual Environment
conda create -p ./venv python=3.13.9 -y

## Command to activate the virtual environment
conda activate ./venv

## Command to deactivate the virtual environment
conda deactivate

## Install all libraries listed in requirements.txt
pip install -r requirements.txt

# Install ipykernel to run ipynb files
pip install ipykernel