# ================================
# nginx/Dockerfile
# ================================
FROM nginx:alpine

# Remove default config
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom Nginx config
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf

# Copy frontend build output (relative to project root)
COPY frontend/dist /usr/share/nginx/html

# Expose port
EXPOSE 80
