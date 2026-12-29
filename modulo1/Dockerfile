# ATENÇÃO: esta imagem escuta na porta 8084, mas os manifestos (nginx-pod.yaml e
# nginx-deployment.yaml) usam a imagem oficial nginx:1.27 na porta 80.
# Ou seja, esta imagem customizada não roda no cluster (serve apenas à demo de Docker).
FROM nginx:alpine

# Remove a config padrão
RUN rm /etc/nginx/conf.d/default.conf

# Copia a nossa config do nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copia o HTML que vamos usar na demo
COPY index.html /usr/share/nginx/html/index.html

# Expondo a porta 8084
EXPOSE 8084

# Start do nginx
CMD ["nginx", "-g", "daemon off;"]