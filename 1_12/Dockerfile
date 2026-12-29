FROM ubuntu:22.04
WORKDIR /usr/src/app
RUN apt-get update && apt-get install -y curl ca-certificates xz-utils && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL https://nodejs.org/dist/v16.20.2/node-v16.20.2-linux-x64.tar.xz -o /tmp/node.tar.xz && tar -xJf /tmp/node.tar.xz -C /usr/local --strip-components=1 && rm /tmp/node.tar.xz
COPY . .
RUN npm install
RUN npm run build
RUN npm install -g serve
EXPOSE 5001
CMD ["serve", "-l", "5001", "-s", "build"]
