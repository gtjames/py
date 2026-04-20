 here’s a complete, runnable example of building a Python Docker image from scratch, with best practices for dependency management and security.
1️⃣ Project Structure
```
my-python-app/
│
├── app.py
├── requirements.txt
└── Dockerfile
```
2️⃣ Example Python App (`app.py`)

3️⃣ Dependencies (`requirements.txt`)

4️⃣ `Dockerfile`

5️⃣ Build & Run the Docker Image
In your terminal:
###### Build the image (tag it as my-python-app)
```bash
docker build -t my-python-app .
```

###### Run the container
```bash 
docker run -d -p 5001:5001 my-python-app
```

6️⃣ Test in Browser or Curl
Visit:
[My Python app](http://localhost:5001)
Or:
```bash
curl http://localhost:5001
```

Stopping the app
```bash
docker ps
```

Copy the Container ID
```docker stop a1b2c3d4e5f6```

or by name
```docker stop my-python-app-container```


✅ Best Practices Used Here
* Use __slim variants__ to reduce image size and build time.
* --no-cache-dir in pip → avoids unnecessary cache files.
* Separate dependency installation → improves Docker layer caching.
* Environment variables → better Python runtime behavior in containers.
* Minimal apt packages → reduces image size and attack surface.
* Pin Python and dependency versions for reproducibility.
* Add a .dockerignore file to exclude unnecessary files.
