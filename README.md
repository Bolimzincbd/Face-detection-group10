After unzip, start it like this:

    cd .../backend
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    uvicorn main:app --reload

Then open:

    frontend/index.html

or run frontend server:

    cd ../frontend
    python -m http.server 5500
  
Then open:

    http://127.0.0.1:5500
