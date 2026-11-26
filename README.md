# Soporte Tier 3 · Retro

[Abrir Tier 3 Retro](https://alex-carrera.github.io/tier3-retro/) · [Juego cooperativo](https://alex-carrera.github.io/tier3-retro/juego/) · [Repositorio](https://github.com/alex-carrera/tier3-retro) · [Servidor](https://juntos-retro.onrender.com)

Retrospectivas compartidas para hasta 30 personas, con música, bloques de cinco minutos, votos, acciones e historial permanente. El juego de seis retos para 2–7 personas es opcional y tiene su propia entrada. Android, iPhone y computadora desde el navegador.

## De la aventura a la retro

1. En la página **Juego cooperativo**, elige **Jugar con el equipo** para crear una sala, comparte su enlace o QR y espera al equipo.
2. Todos marcan «Estoy listo» y quien facilita inicia.
3. Completen seis retos con cuerdas, caídas, agarres, cintas y ráfagas.
4. Cuando todos llegan a la última salida, el tablero de retro se abre automáticamente para todo el equipo.
5. Escriban ideas, voten y acuerden acciones. La retro queda guardada en Supabase.

La página principal abre únicamente la aplicación de retro. Elige **Crear una retro**: se abre un tablero compartido sin tener que completar niveles ni esperar a otra persona. Comparte su enlace privado para que entre el equipo. Puedes volver a tableros anteriores desde **Mis retrospectivas guardadas**.

Quien facilita también puede abrir el tablero desde la sala o el botón «Retro» durante un nivel, para respetar el tiempo de la reunión. Eso termina la aventura de esa sala. Cada aplicación tiene una demo local; sus notas no se guardan en la nube. El juego lleva a la aplicación de retro al terminar o pulsar «Retro», conservando la identidad y el facilitador.

## Controles y cooperación

- Flechas o A/D: moverse.
- Espacio, W o flecha arriba: saltar.
- **E, mantenida:** agarrar a una persona cercana y frenar. **E + Espacio, mantenidos:** recoger cuerda gradualmente para izar a un compañero colgado, apoyándote en suelo o en una cuerda que rodea una plataforma. En celular, mantén **Agarrar + Saltar**. Suelta E para liberar un agarre manual; las cuerdas permanentes siguen uniendo al equipo.
- Si la cuerda queda apoyada sobre una plataforma y ambos están colgados, mantén **Salto + dirección hacia la plataforma** para trepar, incluso si están a la misma altura. Aparece una pista en el escenario. Esto necesita el apoyo real de la cuerda en el terreno; saltar en el aire libre no crea un anclaje.
- En celular aparecen botones de movimiento, salto y **Agarrar**. Usa orientación horizontal para ver mejor el escenario.
- Coordinen por el audio de su llamada; no hay voz ni chat en el juego.

### Seis niveles

1. **Unidos desde el inicio:** cuerdas por parejas, una chispa propia y la obligación de llegar juntos.
2. **Contra la corriente:** dos cintas opuestas desplazan al equipo mientras todos deben sostener sus botones de color durante 1,9 segundos. Agarrar/frenar permite mantener la posición.
3. **Arrastre en equipo:** una cadena de jugadores, un bloque que retrocede sin suficiente empuje y ráfagas en contra. Hacen falta cinco de siete personas (o ambas en una pareja).
4. **No sueltes la cuerda:** plataformas sobre un río con caídas reales. Quien queda arriba puede frenar e izar al compañero. Si todo el grupo conectado cae demasiado, vuelve al último punto de control que alcanzaron todos; las chispas recogidas se conservan.
5. **Relevo en movimiento:** turnos sobre cintas opuestas, con ventanas verdes de 1,25 segundos y 0,8 segundos de pulsación. El dueño entra y sostiene su botón; si esperaba encima antes de su turno, debe salir y volver a entrar.
6. **Todos o ninguno:** una cadena completa cruza el río y mantiene los botones de color a distintas alturas durante tres segundos, resistiendo el viento.

La física usa subpasos a 120 Hz, colisiones continuas por eje y tensión que conserva el movimiento tangencial. La cuerda distribuye el peso entre los personajes y rodea los bordes de las plataformas; agarrar en el aire no crea un anclaje. El rescate acorta la cuerda a 38 píxeles por segundo, sin teletransportar al compañero. Las plataformas más estrechas y las ráfagas exigen coordinar los saltos y apoyarse antes de izar.

Las salas de juego viven en memoria: se pausan ante una desconexión y permiten volver al recargar la pestaña. Un reinicio del servidor borra las partidas en curso. El historial de retro se guarda por separado y sobrevive a esos reinicios.

## El tablero de retro

Tres columnas: **Lo que funcionó**, **Podemos mejorar** y **Próximos pasos**. Cada participante escribe tarjetas y edita las suyas; quien facilita puede ordenar y editar las del equipo.

- Etapas: Escribir → Acordar acciones → Cerrada. Quien facilita puede reabrirla.
- Se vota mientras se escribe y conversa en cada punto, sin una etapa de votación separada. Tres votos por persona; se pueden retirar para cambiar de idea.
- Acciones con responsable y estado pendiente/hecha.
- Búsqueda, título editable y descarga de notas en Markdown.
- Tres pistas relajantes incluidas en la web, una por columna: **Dream Culture**, **Meditation Impromptu 01** y **Easy Lemon**, de Kevin MacLeod, bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Los créditos y las fuentes están en el tablero y en `public/audio/CREDITS.md`. No se abre Spotify ni se requiere una cuenta de música.
- Historial guardado y reapertura desde «Mis retrospectivas guardadas».
- El enlace privado del tablero permite que el squad vuelva a leer y participar. Guárdenlo en un lugar compartido de confianza.

### Cinco minutos por punto

1. En **Lo que funcionó**, quien facilita pulsa **Empezar 5 minutos**. Se habilita esa columna y empieza la música.
2. Cada participante toca **Activar música** una vez en su dispositivo. Puede ajustar su volumen o silenciarse sin afectar al equipo.
3. Al llegar a **00:00**, se bloquean las tarjetas nuevas y se detiene el audio automáticamente. Los borradores se conservan. Es momento de discutir las ideas, sin límite de tiempo.
4. Quien facilita pulsa **Siguiente punto** y después **Empezar 5 minutos** para **Podemos mejorar**. Repitan para **Próximos pasos**.
5. Tras discutir el tercer punto, **Acordar acciones** permite acordar responsables y cerrar la retro. Los votos se dan durante la escritura y discusión de los puntos.

Se puede **Pausar** y reanudar con el tiempo restante, pasar a discutir antes del límite o dar **Otros 5 minutos** a la misma columna. El avance entre puntos siempre es manual. El servidor controla el plazo compartido y rechaza tarjetas tardías o de otra columna. Si alguien entra tarde o reconecta, se incorpora al mismo bloque y al punto correspondiente de la pista. La música se detiene al perder la conexión y al salir del tablero. El reloj continúa si alguien se desconecta.

La fecha de vencimiento se guarda en el historial. Al recuperar una retro vencida se pasa a discusión; no se inicia otro punto automáticamente. Las retrospectivas anteriores a esta función conservan la escritura libre hasta que quien facilita inicia su primer bloque. El corte del audio se programa también en el reloj de audio del dispositivo para no depender del refresco de la pestaña.

La lista de enlaces y la identidad de cada participante se recuerdan en ese navegador. Las notas se guardan en la nube. Si cambias de navegador o borras sus datos, usa el enlace privado para volver a entrar; te reconocerá como un participante nuevo si no conservas tu identidad anterior. No existe un directorio público de retrospectivas.

La interfaz indica **Guardando historial**, **Historial guardado** o un error con reintento. Si hay un fallo de conexión con el almacenamiento, descarga las notas antes de cerrar la sesión. Capacidad: 200 tarjetas por tablero, 600 caracteres por tarjeta y hasta 30 participantes en la etapa de retro.

## Desarrollo

Node.js 20.19 o superior:

```sh
npm ci
npm run dev
```

Abre `http://localhost:3000/` para la retro y `http://localhost:3000/juego/` para el juego. Para un teléfono en la misma Wi-Fi, abre la IP local de la computadora y el puerto 3000. El enlace/QR debe generarse desde esa dirección, no desde localhost.

```sh
npm test
npm run build
npm start
```

Los tests verifican plazos de cinco minutos, pausa/reanudación, permisos del facilitador, rechazo de tarjetas tardías, recuperación de bloques guardados y los seis recorridos con dos y siete jugadores, agarre/arrastre, frenado, rescates, puntos de control, turnos, sincronización, edición concurrente, votos, permisos del tablero y una sala real con siete conexiones. Los tests de servidor usan un almacén de memoria para no crear notas de prueba en la nube. El proyecto Supabase y la aplicación publicada se comprueban además por separado.

## Publicación

GitHub Pages aloja la interfaz. Render ejecuta el servidor Node/WebSocket y también puede servir la web completa. La variable de repositorio `VITE_MULTIPLAYER_URL` apunta a `https://juntos-retro.onrender.com` y se incorpora al compilar. El workflow de Pages ejecuta tests y build.

Render usa `render.yaml`, plan Free, una única instancia, `npm ci --include=dev && npm run build` y `npm start`. Su health check es `/health`. El plan puede dormir por inactividad; abre la web antes de la reunión. Cuando actualices la lógica del servidor, despliega también la última versión en Render.

## Historial permanente y acceso

Proyecto Supabase dedicado: **Soporte Tier 3 Retro**. El esquema reproducible está en `supabase/schema.sql`. La configuración de la aplicación está en `server/storage-config.js`: contiene la URL y una **clave publicable**, no una clave privilegiada.

Cada tablero obtiene una clave aleatoria de 256 bits. En Supabase solo se guarda su hash; las políticas RLS exigen esa clave adicional en la cabecera de la petición. Sin el enlace correcto, la API no devuelve las notas. El enlace lleva la clave en el fragmento, que no se envía como parte de una petición de página. El documento persistido no incluye tokens de participantes en texto plano.

Las notas se guardan al crear el tablero y después de cada cambio, con reintentos y estado de guardado visible. Los enlaces de acceso son compartidos por el squad: quien los tenga puede leer y participar, sin crear una cuenta. Para instalar en otro proyecto aplica el esquema una vez y cambia la configuración publicable. No uses `service_role` ni claves secretas en el código del navegador.

## Entradas independientes y direcciones anteriores

Vite compila dos páginas HTML: `index.html` y `juego/index.html`. La retro no importa Phaser, los bots ni el renderer. `scripts/verify-build.mjs` comprueba esa separación y que los recursos de ambas páginas se resuelvan al recargar. Los módulos de perfil, historial y direcciones viven en `src/common/`; las sesiones usan claves diferentes para retro y juego. Los perfiles y enlaces del navegador anteriores siguen siendo compatibles.

El comando WebSocket `create-retro` crea un tablero directamente, sin un lobby ni jugadores listos. El paso desde una partida conserva durante 30 segundos a quien facilita mientras el equipo cambia de página.

El sitio de compatibilidad de la dirección anterior está en `compat/juntos-retro/`. `node scripts/generate-legacy.mjs` regenera sus páginas de redirección. Conserva los fragmentos privados de retro y envía las invitaciones `?sala=` a `/tier3-retro/juego/`. El repositorio principal es `alex-carrera/tier3-retro`; el anterior queda solo para compatibilidad. El hostname interno del servidor de Render se mantiene para conservar las conexiones existentes.
