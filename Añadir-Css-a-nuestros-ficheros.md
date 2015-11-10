[AÑADIR CSS A NUESTROS FICHEROS](https://github.com/josemart/HTML_y_CSS/wiki/A%C3%B1adir-Css-a-nuestros-ficheros)Añadir Css a nuestros ficheros  
**1ª Forma**  
No debe usarse 
```css
<!doctype html>
<html>

<head>
<title>Page Title</title>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>
```


**2ª Forma**  
Se usa en raras ocasiones, cuando nuestra web consta de una sola página.
```css
<!doctype html>
<html>

<head>
<title>Page Title</title>
<style>body {color: red;}</style>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>
```

**3ª Forma**  
Uso correcto para incrustar CSS
```css
<!doctype html>
<html>

<head>
<title>Page Title</title>
<link rel="stylesheet" href="micss.css">
</head>
<body>
Hola Mundo
</body>
</html>
```
