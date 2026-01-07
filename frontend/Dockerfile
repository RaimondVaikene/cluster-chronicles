FROM nginx:alpine

# Copy the WEB SERVER nginx config (not load balancer config)
COPY nginx-web.conf /etc/nginx/conf.d/default.conf

# Copy frontend files
COPY index.html /usr/share/nginx/html/

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]