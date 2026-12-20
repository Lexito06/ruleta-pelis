<div align="center">

# 🎬 ¿Qué vemos hoy?

**La ruleta de películas para decidir sin discutir.**
Cada uno añade películas desde su casa y el azar elige por los dos.

![HTML5](https://img.shields.io/badge/HTML5-single%20file-d8a24a?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-tiempo%20real-f5a623?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages-2a6f61?style=flat-square)

</div>

<!-- Añade aquí una captura de pantalla, por ejemplo: ![Captura](captura.png) -->

---

## ✨ ¿Qué es?

Una página web para elegir película en pareja (o en grupo pequeño). Cada persona entra por su cuenta, añade los títulos que le apetecen y todos ven la misma lista al instante. Cuando llega el momento, se gira la ruleta y sale una película para todos a la vez.

Se acabó el «¿qué quieres ver?» «No sé, ¿tú?».

---

## 🍿 Cómo se usa

1. **Entra** en la página y escribe tu nombre y un **código de sala**. Los dos tenéis que poner el mismo código.
2. **Añade películas** escribiendo el título y pulsando Enter. Lo que añade uno aparece en la pantalla del otro sin recargar.
3. **Gira la ruleta** y mira cómo cae. Sale la misma película en las dos pantallas.
4. Si ya la habéis elegido, **quítala de la lista** con un botón y listo para la próxima noche.

> 💡 El botón **Copiar enlace** de la cabecera copia una dirección que ya lleva el código de sala. Quien la abra solo tiene que poner su nombre.

---

## 🎰 Qué puedes hacer

| | |
|---|---|
| ➕ **Añadir** | Escribe un título y pulsa Añadir. Aparece en la lista y en la ruleta de todos. |
| ❌ **Borrar** | Cada película tiene su botón `×`. |
| 🎲 **Mezclar** | Cambia al azar el orden de los nombres en la ruleta. |
| 🎰 **Girar** | Elige una película al azar, con la misma animación para todos. |
| ✅ **Quitar la elegida** | Tras el giro, saca esa película de la lista con un clic. |
| 🗑️ **Vaciar** | Borra toda la lista (pide confirmación). |
| 🔑 **Salas privadas** | Cada grupo usa su propio código, sin mezclarse con otros. |

Algunos detalles:

- No se pueden repetir títulos.
- Hacen falta al menos 2 películas para girar o mezclar.
- Mientras la ruleta gira, los botones de editar se bloquean para que nada cambie a mitad de giro.
- Si entras justo después de un giro, verás «La última que salió» sin tener que volver a girar.
- Un indicador en la cabecera te dice si estás sincronizado o sin conexión.

---

## 🧠 Cómo funciona por dentro

La página es un único archivo HTML alojado en GitHub Pages, que por sí solo no puede guardar datos. Para que todos veáis la misma lista, usa **Firebase Realtime Database**: cada navegador lee y escribe en una sala compartida y Firebase avisa a los demás en tiempo real.

```
   Tu navegador  ──┐                                   ┌──  El de tu pareja
                   ├──►  Firebase Realtime Database ◄──┤
                   └──        sala: tu código        ──┘
```

Cuando alguien gira, la película ganadora se decide **una sola vez** y se guarda junto con el número de vueltas. Cada navegador anima la ruleta hasta ese resultado, y por eso todos ven exactamente lo mismo.

Hecho con HTML, CSS y JavaScript puro. La ruleta está dibujada con `<canvas>`. No hay frameworks ni instalación.

---

## ❓ Preguntas rápidas

**¿Necesito crear una cuenta?**
No. Solo un nombre y un código de sala.

**¿Qué es el código de sala?**
Una palabra o frase que elegís entre vosotros, por ejemplo `nuestra-noche-de-cine`. Quien entra con el mismo código ve la misma ruleta. Da igual si usas mayúsculas, tildes o espacios: se normaliza solo.

**¿Alguien más puede ver o tocar mi lista?**
Solo quien conozca tu código de sala. Elige uno largo y difícil de adivinar, y no se lo des a nadie que no deba ver tu lista.

**¿Se guardan datos personales?**
Solo los títulos de las películas y el nombre que escribas al entrar, y tu nombre y tu código se recuerdan en tu navegador. No pidas ni guardes nada importante aquí.

**¿Funciona en el móvil?**
Sí. En pantallas pequeñas la ruleta y la lista se colocan una debajo de la otra.

**¿Y si no hay internet?**
El indicador muestra «Sin conexión». Los cambios se envían cuando vuelve la conexión.

---

<div align="center">

Hecho para elegir peli sin discutir 🍿

</div>
