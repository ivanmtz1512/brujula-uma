# Brújula UMA

Chatbot de orientación financiera sobre créditos en UMA (CDMX).
Proyecto: "El dilema de la vivienda en la CDMX y los créditos en UMA".

## Usar en línea
https://TU-USUARIO.github.io/brujula-uma/

La primera vez, Puter pide iniciar sesión (gratis) en una ventana emergente: permítela.

## Usar en local
1. Descarga el repositorio (Code → Download ZIP) y descomprímelo.
2. Instala Python si no lo tienes.
3. En la carpeta, abre una terminal y ejecuta: `python -m http.server 8001`
4. Abre http://localhost:8001

No abras `index.html` con doble clic: el micrófono y la IA necesitan localhost o https.

## Agregar al dashboard
```html
<iframe src="https://TU-USUARIO.github.io/brujula-uma/"
        width="100%" height="650" style="border:none; border-radius:12px;"
        allow="microphone"></iframe>
```
