# ================================
#  nginx/Dockerfile
# ================================
FROM nginx:alpine

# Remove default config
RUN rm /etc/nginx/conf.d/default.conf

# Copy our custom Nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy frontend static build
COPY ../frontend/dist /usr/share/nginx/html

# Expose port
EXPOSE 80
