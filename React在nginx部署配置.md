React Nginx Settings
```
server {
  listen 80 ;
  root /var/www/html/reactjs-practice/project/build;
  index index.html;
  server_name domain.com;
  location / {
    try_files $uri /index.html;
  }
}
```