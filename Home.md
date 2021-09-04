Welcome to the endstat wiki!

Here you will find information for each main feature.

# Setup for local deployment
1. Clone the repository
2. Move into the directory `cd endstat`
3. `python -m venv venv`
4. Activate the virtual environment, Linux: `source venv/bin/activate`
5. `pip install -r requirements.txt`
6. `export FLASK_APP=endstat`
7. `flask init-db'

### For Flask only
8. `flask run`

### For Docker
8. `bash start.sh`
