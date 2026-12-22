# Monitoreo del oso de anteojos · ACP Chaparrí

Sistema web con inteligencia artificial que encuentra osos de anteojos en las fotos y videos de las cámaras trampa del Área de Conservación Privada Chaparrí (Lambayeque, Perú) y **reconoce a cada oso por las manchas de su cara**. Está en producción en un servidor propio, para el equipo de guardaparques de la reserva.

**Sistema en línea:** [osos.observer](https://osos.observer). Solo pueden entrar las cuentas del equipo de la reserva, que se crean por invitación.

> **Caso de estudio.** El código y las fotos son privados porque pertenecen al proyecto con la ACP Chaparrí. Aquí se explica qué hace el sistema, cómo funciona por dentro y qué resultados tiene. En las capturas, las fotos de las cámaras se reemplazaron por recuadros grises y no aparece la ubicación de ninguna cámara.

**13 osos en el catálogo · 12 080 imágenes en el conjunto de datos · 94,1 % de nombres correctos · 186 pruebas automáticas · despliegue automático**

Python · PyTorch (YOLOv11, EfficientNetV2 con ArcFace) · FastAPI · SQLite · ReportLab · Docker · GitHub Actions

![Revisión de una foto: el sistema reconoce a oso_8 con un parecido de 0,97](capturas/revisar.jpg)

*Revisión de una foto. El sistema encontró un oso (recuadro naranja), ubicó su rostro (recuadro verde) y lo reconoció como oso_8 con un parecido de 0,97. El siguiente candidato llega a 0,16. El guardaparque confirma o corrige con un clic.*

## El problema

Las cámaras trampa de Chaparrí toman miles de fotos, muchas vacías o con otros animales. Encontrar las que tienen osos y saber **qué oso** es cada uno se hacía a mano, mirando las manchas claras de la cara: un trabajo lento y que dependía de quién mirara. El oso de anteojos es una especie vulnerable. Saber qué individuos viven en la reserva, cuándo aparecen y con quién es el dato que se usa para protegerlos.

## De la cámara trampa al informe en PDF

```mermaid
flowchart TD
    A["Cámara trampa<br/>en el bosque seco"] -->|"el guardaparque recoge la tarjeta"| B["Carga en la web<br/>fotos y videos por lotes"]
    B --> C["Filtro de entrada<br/>descarta fotos repetidas y capturas de pantalla"]
    C --> D1
    subgraph IA["Análisis automático en segundo plano"]
        D1["1 · ¿Qué animal es?<br/>YOLOv11s"] -->|"cada oso"| D2["2 · ¿Dónde está su rostro?<br/>YOLOv11n"]
        D2 -->|"cada rostro"| D3["3 · ¿Qué oso es?<br/>EfficientNetV2-S + ArcFace<br/>comparado con el catálogo"]
    end
    D3 -->|"parecido de 0,80 o más"| E["Nombre propuesto<br/>por ejemplo, oso_8"]
    D3 -->|"parecido menor"| F["Sin identificar"]
    E --> G["Revisión del guardaparque<br/>confirma o corrige"]
    F --> G
    G --> P["Informe en PDF<br/>sin la ubicación de las cámaras"]
    F --> H["Posibles osos nuevos<br/>el administrador decide"]
    H -->|"oso nuevo, sin reentrenar"| K[("Catálogo de osos")]
    K -.->|"se usa en el siguiente análisis"| D3
```

1. **Carga.** El guardaparque sube la tarjeta de la cámara: fotos y videos por lotes, con reintentos si se corta la conexión. Las fotos repetidas se descartan por su huella SHA-256 y se aceptan las fotos HEIC y MPO del iPhone. Un filtro rechaza capturas de pantalla e imágenes reenviadas.
2. **Análisis.** Corre en segundo plano y la página muestra el avance en vivo. En los videos se analiza un fotograma cada 2 segundos.
3. **Revisión.** El sistema marca las fotos donde pudo equivocarse. Cada corrección queda guardada para medir los errores del modelo y volver a entrenarlo.
4. **Catálogo.** Cada oso tiene una ficha con sus rostros de referencia, a qué hora y en qué meses se le ve y con qué otros osos aparece. Los rostros que no coinciden con nadie se agrupan por parecido. El administrador decide si son de un oso conocido o registra uno nuevo, y el cambio vale desde el siguiente análisis, sin reentrenar.
5. **Informe en PDF** de una carga, de un periodo o de un oso, listo para firmar. Nunca incluye la ubicación de las cámaras, solo su código.

## Cómo reconoce a cada oso

Cada foto, o fotograma de un video, pasa por tres modelos en cascada:

| Etapa | Modelo | Qué hace |
|---|---|---|
| 1 | YOLOv11s (800 px) | Encuentra los animales y dice si son oso de anteojos, zorro u otro animal |
| 2 | YOLOv11n (640 px) | Ubica el rostro dentro del recorte de cada oso |
| 3 | EfficientNetV2-S con ArcFace (256 px) | Convierte el rostro en un vector de 512 números y lo compara con los de cada oso del catálogo |

Sobre los modelos hay reglas que resolvieron fallos medidos en fotos reales:

- **Banda de duda:** un oso con confianza entre 0,40 y 0,60 se acepta solo si hay otro oso seguro en la misma foto. Cuando aparecía solo, solía ser una hoja o una sombra.
- **Un rostro por oso y un nombre por foto:** si dos osos reclaman el mismo rostro o el mismo nombre, se lo queda el más parecido.
- **Varios rostros de referencia por oso:** el rostro se compara con todas las referencias de cada oso y cuenta la que mejor coincide, no un promedio.
- **Equivocarse de nombre es peor que decir «sin identificar».** Un nombre errado ensucia el registro de qué oso se vio y cuándo. Un «sin identificar» solo significa que alguien tiene que mirar la foto.
- **Videos:** los rostros se separan por oso y cada oso se identifica con el promedio de todos sus rostros.

## El sistema en uso

| Resultados de una carga | Ficha de un oso |
|---|---|
| ![Carga de 28 fotos analizadas: 18 con oso, 4 zorros, 2 otros animales y 4 vacías](capturas/carga.jpg) | ![Ficha de oso_8: rostros de referencia, cuándo se le ve y avistamientos](capturas/oso.jpg) |
| **Posibles osos nuevos** | **Inicio del administrador** |
| ![Rostro sin identificar comparado con oso_6 del catálogo, con parecido 0,74](capturas/osos-nuevos.jpg) | ![Cifras, tareas pendientes y los osos más vistos](capturas/inicio.jpg) |

| Informe en PDF: portada y resumen | Informe en PDF: anexo de avistamientos |
|---|---|
| ![Primera página del informe de una carga](capturas/informe-portada.jpg) | ![Registro de avistamientos con fecha, oso, parecido y momento del día](capturas/informe-anexo.jpg) |

## Resultados

Medidos en la tesis con 12 080 imágenes únicas (4 558 eventos de captura) y 21 videos. Las fotos se separaron por evento, se quitaron duplicados por hash y se reservaron 1 100 imágenes que el entrenamiento nunca vio.

| Medida | Resultado |
|---|---|
| Detección del oso: precisión | 0,962 |
| Detección del oso: exhaustividad | 0,913 (0,795 en fotos infrarrojas de noche) |
| Detección del oso: especificidad | 0,964 |
| Detección de especies: mAP@0,5 en eventos no vistos | 0,804 |
| Ubicación del rostro: mAP@0,5 | 0,938 |
| Identificación: exactitud TOP-1 entre 13 osos | 0,863 |
| Nombres que el sistema completo puso bien en el conjunto reservado | 94,1 % |

Analiza una foto en menos de un segundo en un procesador común, sin tarjeta gráfica.

## Pruebas y despliegue automático

- **186 pruebas automáticas** con pytest. Cubren permisos por rol, carga y deduplicación, análisis, revisión y correcciones, catálogo, informes, videos, fotos del iPhone, áreas y el filtro de capturas.
- **Integración continua:** en cada cambio, GitHub Actions corre las pruebas y revisa el código (ruff), los scripts (ShellCheck), el Dockerfile (hadolint), los propios flujos de trabajo (actionlint) y las dependencias con vulnerabilidades conocidas (pip-audit).
- **Despliegue automático:** cada cambio que entra a la rama principal llega solo al servidor, siempre que pase todas las revisiones.

```mermaid
flowchart LR
    P["Cambio en la<br/>rama principal"] --> CI["Pruebas y<br/>revisiones"]
    CI --> I["Imagen Docker<br/>publicada en GHCR"]
    I --> T["Trivy<br/>vulnerabilidades"]
    T -->|"SSH con comando forzado"| S["Servidor: descarga,<br/>respalda la base y reinicia"]
    S --> V{"¿Responde bien?"}
    V -->|"sí"| OK["Nueva versión<br/>en producción"]
    V -->|"no"| R["Vuelve sola a la<br/>versión anterior"]
```

El servidor es un VPS con Docker Compose y Caddy, que da HTTPS automático y retiene las peticiones mientras la aplicación se reinicia. Cada versión se publica con la etiqueta de su commit, y desde GitHub se puede volver a cualquiera de ellas. La llave SSH de GitHub solo puede ejecutar las órdenes del despliegue, y el servidor no guarda ningún token de GitHub de larga duración. Los modelos no están en el repositorio: viajan en un release privado y se verifican con SHA-256 al construir la imagen.

## Seguridad y privacidad

- **La ubicación de las cámaras** solo la ven el administrador y el coordinador del área. No aparece en informes, fichas ni gráficos, porque revelaría dónde están los osos.
- **Las fotos** se sirven solo con sesión y permiso, sin metadatos EXIF.
- **Cuentas:** no hay registro abierto. El administrador invita con códigos de un solo uso que vencen en 7 días. Las contraseñas usan PBKDF2-SHA256 con 600 000 iteraciones, y la cuenta se bloquea 10 minutos después de 5 intentos fallidos.
- **Roles:** administrador, coordinador, guardaparque y consulta. Una misma instalación atiende a varias áreas de conservación, cada una con sus cuentas, cámaras y catálogo.
- **Web:** token CSRF en todos los formularios, cookies `HttpOnly` y `SameSite`, y cabeceras CSP y `X-Frame-Options`.

## Historia

El sistema nació como la tesis de Ingeniería de Sistemas de Fredy Huatay Guerrero en la Universidad Señor de Sipán (2026).

**La primera versión fue `panel-osos-chaparri`:** una aplicación de escritorio en la reserva, que analizaba las tarjetas completas, y un panel web en Streamlit al que enviaba los avistamientos. El panel usaba Supabase para las cuentas y los datos, y Hugging Face para los modelos. Su consulta rápida aceptaba hasta 10 fotos por vez.

Entre noviembre y diciembre de 2026 todo pasó a esta aplicación web, que hace la carga, el análisis, la revisión y los informes en un solo lugar. Se ajustó después de probarla con un guardaparque. Más tarde se le agregaron los videos, varias áreas de conservación, el rol de coordinador y el despliegue automático.

## Sobre este repositorio

Solo contiene este documento y sus capturas. El código fuente, los modelos y las fotos son privados mientras se tramita el permiso de la ACP Chaparrí para publicarlos. Las capturas salen de una instalación de prueba con las fotos de demostración de la tesis: cada foto de cámara se reemplazó por un recuadro gris, y la cámara de prueba no tiene ubicación.
