Pour vous installer une version de dév local avec Docker:

- docker/DockerFile :
```
FROM httpd:2.4

# Define user
ARG USER=appuser
ARG USER_ID=1000
ARG GROUP_ID=1000

RUN groupadd -g ${GROUP_ID} ${USER} \
    && useradd -m -u ${USER_ID} -g ${GROUP_ID} ${USER}

# Change ownership of the web and log directories so the user can access them.
RUN chown -R ${USER}:${USER} /usr/local/apache2/htdocs/
RUN chown -R ${USER}:${USER} /usr/local/apache2/logs/

# Enable SSI by loading the module directly in httpd.conf.
RUN echo 'LoadModule include_module modules/mod_include.so' >> /usr/local/apache2/conf/httpd.conf

# Enable the reading of .htaccess files.
RUN sed -i 's/AllowOverride None/AllowOverride All/' /usr/local/apache2/conf/httpd.conf

# Switch to the non-root user
USER ${USER}

EXPOSE 80
```

- docker/compose.yaml :

```
services:
  apache:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: indignons-nous
    ports:
      - "8080:80"
    volumes:
      - ../:/usr/local/apache2/htdocs/
    restart: unless-stopped

  node:
    image: node:18-alpine
    container_name: live_reload
    volumes:
      - ../:/app
    working_dir: /app
    ports:
      - "3000:3000" # Access the site on this port to have live reload (html, css)
      - "3001:3001" # BrowserSync dashboard (logs, settings...)
    command: npx browser-sync start --proxy "http://apache:80" --files "**/*"
```