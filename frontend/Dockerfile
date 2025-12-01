# Build stage
FROM node:20 AS build
WORKDIR /app
COPY package.json ./
COPY .env ./
RUN npm install
COPY src ./src
COPY public ./public
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
