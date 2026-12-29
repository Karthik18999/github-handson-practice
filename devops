# 1. Start from an official base image
FROM ubuntu:24.04

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy application files from your host into the image
COPY . .

# 4. Run build or package installation commands
RUN apt-get update && apt-get install -y curl

# 5. Document the port the application listens on
EXPOSE 8080

# 6. Define the default command when the container starts
CMD ["echo", "Container is running"]

