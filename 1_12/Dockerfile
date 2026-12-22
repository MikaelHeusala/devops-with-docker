FROM ubuntu:22.04

WORKDIR /usr/src/app

# Install Node.js 16
RUN apt-get update && apt-get install -y curl
RUN curl -fsSL https://deb.nodesource.com/setup_16.x | bash -
RUN apt-get install -y nodejs

# Copy project files
COPY . .

# Install dependencies
RUN npm install

# Build React application
RUN npm run build

# Install serve
RUN npm install -g serve

EXPOSE 5001

# Start application
CMD ["serve", "-s", "-l", "5001", "build"]