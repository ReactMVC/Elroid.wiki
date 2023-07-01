# Important note. 
If you build a router with Elroid, add these so that when https://copy.reactmvc.ir/about is refreshed, you will not get a 404 error.
<br>

For Apache
```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ index.html [L,QSA]
```
For Nginx
```
location / {
    try_files $uri $uri/ /index.html;
}
 ```
Apache in the .htaccess file and Nginx in the nginx.conf file 
# Simple Route
index.html
```html
<!DOCTYPE html>
<html>

<head>
    <title>My App</title>
</head>

<body>
    <div id="app"></div>

    <script src="Elroid.js"></script>
    <script src="App.js"></script>
</body>

</html>
```
App.js
```js
class HomeComponent extends ElComponent {
    constructor() {
        super({
            el: '#app',
            template: `
          <div>
            <h1>Welcome to the Home Page</h1>
            <p>Click the links in the navigation bar to go to other pages.</p>
          </div>
        `,
            data: {},
            route: '/',
        });
    }
}

const router = new ElRouter({
    el: '#app',
    routes: [
        { route: '/', component: HomeComponent },
    ],
    defaultRoute: '/',
});
```