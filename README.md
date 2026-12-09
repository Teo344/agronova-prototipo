# AgroNova · Germitech: prototipo funcional del aplicativo móvil

**Abrir el prototipo:** https://teo344.github.io/agronova-prototipo/

Prototipo funcional del aplicativo móvil del kit de monitoreo y control para viveros. Los datos del kit son simulados para poder demostrar cada evento en clase.

## Tecnología elegida

**Aplicación web progresiva (PWA) hecha con HTML, CSS y JavaScript, sin frameworks ni compilación.**

Una PWA es una página web que se instala en el celular como una app: tiene ícono propio, se abre a pantalla completa, funciona sin internet y puede mostrar notificaciones.

## Por qué esta tecnología

| Criterio | Qué necesitaba el proyecto | Cómo lo cumple la PWA |
|---|---|---|
| Fase del proyecto | Un prototipo para validar con usuarios en 0 a 3 meses, no un producto final | Se construye y se modifica en horas. No hay que compilar ni publicar en tiendas. |
| Demostración en clase | Que funcione en el proyector y en el celular de cualquier compañero | Abre en cualquier navegador con un enlace. No hay que instalar Android Studio, Xcode ni Expo Go. |
| Costo | El usuario pidió algo "sencillo y económico" | Cero licencias y cero cuenta de desarrollador (Google Play cobra USD 25 y Apple USD 99 al año). |
| Vivero sin internet estable | Las alertas deben llegar aunque falle la red | Funciona sin conexión. El kit, por su parte, cambia a GSM y avisa por SMS. |
| Alertas al celular | El pedido central del encargado | Soporta notificaciones, vibración y sonido. |
| Simular los eventos | Mostrar heladas y fugas sin tener el hardware armado | Un motor en JavaScript genera las lecturas del ESP32 y unos botones disparan cada evento. |
| Camino al producto real | Conectar después el kit ESP32 | El ESP32 envía sus datos por MQTT o HTTP a un servidor (Firebase, ThingsBoard o Node-RED), y la app solo cambia de leer datos simulados a leer datos reales. Si se quiere estar en Google Play, el mismo código se empaqueta con Capacitor o se pasa a Flutter. |

**Alternativas que se descartaron para esta fase:**

- **Flutter / Kotlin / Swift (app nativa):** exigen instalar el SDK, compilar para cada plataforma y pasar por las tiendas. Flutter queda como opción para la fase 2.
- **React Native / Expo:** requiere un entorno de desarrollo, y cada espectador tendría que instalar Expo Go.
- **Figma (prototipo en imágenes):** solo simula clics. No puede calcular en vivo el diagnóstico de riego ni el índice de riesgo.

## Alcance del prototipo

| Pestaña | Qué demuestra |
|---|---|
| **Inicio** | Lecturas en vivo (temperatura, humedad, sustrato, flujo y presión), estado del kit (energía y conexión) y modo vigilancia de fines de semana y desde las 15:30. Al tocar un sensor se abre su gráfica de 24 h. |
| **Alertas** (campana) | Alertas con acción directa desde el celular y vista previa de cómo llegan por WhatsApp o SMS. |
| **Control** | Diagnóstico del riego por flujo y presión (riego correcto, fuga, aspersor tapado, riego no realizado), válvula, riego programado, modo automático, cortinas y ventilación. |
| **Riesgo** | Mapa del vivero con el índice de riesgo de hongos (damping-off) por bandeja. |
| **Lotes** | Germinación por lote frente a la meta y al lote de julio (50 %), más el informe mensual para la jefatura. |

La red de bioinsumos y la configuración quedan fuera de este prototipo.

## Cómo probar toda la app

Abre el enlace en una laptop. A la izquierda verás el teléfono y a la derecha la guía **"Cómo probar la app"**. En el celular la guía se abre con el botón amarillo **Guía y eventos**.

Cada paso se marca en verde por sí solo cuando lo cumples. Entre un paso y otro puedes pulsar **Operación normal** para dejar el vivero sin fallas.

| # | Paso | Qué hacer | Qué verás |
|---|---|---|---|
| 1 | Ingresar | Pulsa **Ingresar**. El usuario y la clave ya vienen llenos. | Inicio con 4 lecturas que cambian solas. |
| 2 | Historial de un sensor | En Inicio toca **Temperatura aire**. | La gráfica de 24 h. Pasa el cursor encima para ver cada lectura. |
| 3 | Helada | Pulsa el evento **Feriado frío**. Toca el aviso que aparece arriba del teléfono y elige **Cerrar cortinas**. | La alerta queda "Atendida" y en Control las cortinas aparecen cerradas. |
| 4 | Riego a distancia | Pulsa **Sustrato seco en Invernadero 2**. En la alerta elige **Regar 30 min**. | Sube el flujo de riego y el sustrato se recupera. |
| 5 | Fuga | Pulsa **Fuga en la línea de riego** y abre **Control**. Pulsa **Cerrar válvula** y luego **Marcar reparada**. | En la tabla se resalta la fila "Fuga" (flujo alto y presión baja). |
| 6 | Modo automático | En Control activa **Modo automático** y pulsa el evento **Aspersor tapado**. | La app cierra la válvula sola. |
| 7 | Riesgo de hongos | Pulsa **Humedad alta**, abre **Riesgo**, toca una bandeja roja y elige **Encender ventilación**. | B3 y B4 en rojo. Con el tiempo bajan a amarillo y verde. |
| 8 | Falla de luz e internet | Pulsa **Corte de luz** y **Sin internet en el vivero**. | Arriba cambia a "Batería" y "GSM", y las alertas salen solo por SMS. |
| 9 | Gestionar alertas | Toca la **campana**, cambia a **Todas** y marca una alerta como **Atendida**. | Baja el número rojo de la campana. |
| 10 | Informe | Abre **Lotes** y toca **Informe mensual para jefatura**. | El informe con pérdidas evitadas, listo para copiar. |

**Controles de tiempo:** *Pausa*, *Normal* y *Rápido ×4* cambian la velocidad del reloj del vivero (10 minutos por paso). *Avanzar 1 hora* adelanta el reloj de golpe. *Empezar de nuevo* reinicia la demo y la guía.

## Cómo abrirla

- **Con internet:** abre https://teo344.github.io/agronova-prototipo/ en la laptop o en el celular.
- **Sin internet:** descarga el repositorio y abre `index.html` con doble clic. Todo funciona, solo cambia la tipografía.
- **Instalarla en el celular:** abre el enlace en Chrome (Android) o Safari (iPhone) y elige "Agregar a pantalla de inicio". Queda como app con su ícono y funciona sin internet.

> Los lotes y los valores del informe son datos de ejemplo para la demostración.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa: interfaz, simulación del kit y guía de prueba |
| `manifest.webmanifest` | Nombre, colores e ícono para instalarla como app |
| `sw.js` | Service worker: guarda la app para que funcione sin internet |
| `icon.svg` | Ícono de AgroNova |
