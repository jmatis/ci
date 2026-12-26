# Socket CLI used by .github/workflows/socket.yml. Dependabot keeps the Node image and package.json current.
FROM docker.io/library/node:22.24.0-alpine@sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400
WORKDIR /opt/socket
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --no-audit --no-fund
ENV PATH=/opt/socket/node_modules/.bin:$PATH
