# 💕 Carta de San Valentín Animada

## 🎁 ¿Qué es esto?

Una hermosa carta de San Valentín interactiva que incluye:
- ✉️ Sobre animado que se abre al hacer clic
- 💖 Corazones flotantes
- 🖼️ Slideshow de fotos con navegación por teclado (flechas ← →)
- ⌨️ Control completo con teclado (flechas, espaciador)
- 📊 Indicadores visuales de posición y contador de fotos
- 💌 Mensaje romántico personalizable

## 🚀 Cómo usar

1. **Abre el archivo**: Abre `carta_san_valentin.html` en tu navegador web
2. **Haz clic en el sobre**: Verás la animación de apertura
3. **Navega el slideshow**: Usa las flechas ← → del teclado para cambiar de foto
   - También funciona la barra espaciadora para avanzar
   - Puedes hacer clic en los indicadores para ir a una foto específica
4. **Disfruta**: Los corazones flotarán y la carta se desplegará

## 📸 Cómo agregar tus fotos

Para personalizar la carta con tus propias fotos:

1. **Nombra tus fotos** como:
   - `foto1.jpg` 
   - `foto2.jpg`
   - `foto3.jpg`
   - `foto4.jpg`

2. **Guárdalas** en la misma carpeta que `carta_san_valentin.html`

3. **O cambia las rutas** en el archivo HTML buscando cada `<img src="foto1.jpg"` y cambiando la ruta:
   ```html
   <img src="ruta/a/tu/foto.jpg" alt="Nuestra foto">
   ```

4. **Personaliza los pies de foto** buscando `<p class="photo-caption">` en el HTML

**Formatos aceptados**: JPG, PNG, WEBP, GIF

## ✍️ Personaliza el mensaje

Abre `carta_san_valentin.html` y busca la sección `<div class="message">` para:
- Cambiar el texto romántico
- Agregar tu nombre en la firma (busca "Tu [Tu Nombre]")
- Modificar los pies de foto

## 🎨 Cambiar colores

Los colores principales están definidos en `estilos_carta.css` al inicio:
```css
--primary-pink: #ff6b9d;
--dark-pink: #c73866;
--light-pink: #ffafcc;
```

## 💡 Consejos

- El slideshow se controla con las teclas del teclado (flechas o espaciador)
- Las fotos se ajustan automáticamente al tamaño del marco
- Usa fotos horizontales o cuadradas para mejor visualización
- La carta es responsive (se ve bien en móviles)
- Puedes compartir la carpeta completa con tu pareja
- En móviles, toca los indicadores para cambiar de foto

## 🎉 ¡Listo!

Ahora solo falta que agregues tus fotos y personalices el mensaje. ¡Tu pareja va a amar este regalo! 💕
