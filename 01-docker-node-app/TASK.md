Write a Dockerfile that:
Runs a simple Node.js application (using Express).
Listens on port 3000.
Runs in production mode.

Steps: 

Use node:alpine as the base image.
Set a working directory inside the container.
Copy package.json (and package-lock.json if present) into the container.
Install dependencies with npm install --only=production.
Copy the application source code into the container.
Set the environment variable NODE_ENV=production.
Expose port 3000.
Run the application with:node index.js