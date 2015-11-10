Añadir Css a nuestros ficheros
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
```css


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
```css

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
````css
