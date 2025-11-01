# Start from the official Node.js 20 image based on Alpine Linux
FROM node:20-alpine

# Create a new group called "app" and a new user called "app" belonging to that group
RUN addgroup app && adduser -S -G app app 

# Switch to the new user
USER app

# Set the working directory to "/app"
WORKDIR /app

# Copy the package.json file from the current directory to the working directory
COPY package*.json ./ 

# Switch back to the root user
USER root 

# Change the ownership of the current directory to the "app" user
RUN chown -R app:app .

# Switch back to the "app" user
USER app

# Install the dependencies listed in package.json
RUN npm install 

# Copy the current directory contents into the container at the current working directory
COPY . .

# Expose port 5173 to the outside world
EXPOSE 5173

# Set the default command to run when the container starts
CMD npm run dev
