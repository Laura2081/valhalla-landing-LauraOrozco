Use chat gpt y claude porque en chatgpt se me acabaron los tokens muy rapido 
# 1
*¿como hago si necesito crear una rama por seccion de una pagina web en github para hacer el push?*

IA: 
1. Parta siempre de main actualizada

bash
git checkout main
git pull origin main

2. Cree la rama de la sección

bash
git checkout -b seccion/inicio


# 2
*diferencia entre aria labelledby y aria-label*

IA: 
Las dos le dan a un elemento su nombre accesible, es decir, lo que lee un lector de pantalla. La diferencia está en de dónde sale ese texto.

aria-label: escribes el texto directamente en el atributo. Ese texto no se ve en pantalla.

html
<button aria-label="Cerrar">✕</button>

Sirve cuando el elemento no tiene un texto visible que lo describa, como un botón que solo tiene un ícono.

aria-labelledby: apunta al id de otro elemento que ya está en la página, y usa el texto de ese elemento como nombre.

html
<h2 id="titulo-servicios">Nuestros servicios</h2>
<section aria-labelledby="titulo-servicios">

</section>

# 3
*como hago una pregunta desplegable, es decir wue cuando oprima pueda ver su respuesta solo con html*

IA: 
Con HTML puro se hace con las etiquetas <details> y <summary>, sin necesidad de JavaScript:

html
<details>
  <summary>¿Cuánto tarda una revisión?</summary>
  <p>Normalmente entre 3 y 5 días hábiles, según el tamaño del proyecto.</p>
</details>
<summary> es la pregunta. Siempre se ve, y al hacer clic abre o cierra la respuesta.
Todo lo demás dentro de <details> es la respuesta, que queda oculta hasta que se abre.