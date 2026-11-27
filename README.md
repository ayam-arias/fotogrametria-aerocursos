# Curso Profesional de Fotogrametría Aérea con Drones · Aerocursos CG

Sitio didáctico e interactivo con toda la materia del curso de fotogrametría aérea con drones de **Aerocursos CG** (empresa aérea certificada DGAC, AOC N°1630).

**Ver el sitio:** https://ayam-arias.github.io/fotogrametria-aerocursos/

## Contenido

| Módulo | Tema | Laboratorios interactivos |
|---|---|---|
| I | Fundamentos de la fotogrametría | Balance de energía, calculadora de GSD, escala fotográfica |
| II | Fotogrametría aérea con drones | Resolución radiométrica, precisión esperada según GSD |
| III | Planificación de vuelo | Árbol de decisión del dron, planificador de misión con dibujo del plan, tamaño de diana, alturas h = H + N, lista prevuelo |
| IV | Presupuesto y puesta en marcha | Presupuestador por partidas (IVA y boleta de honorarios), monto bruto para un líquido deseado |
| V | Procesamiento en Agisoft Metashape | Guía de 12 pasos, calculadora de RMSE con puntos de chequeo |
| VI | Tecnología multiespectral | Índices NDVI, NDRE, GNDVI, SAVI, OSAVI y NDWI; ejercicio autocorregido |

Cada módulo incluye objetivos, ejemplos resueltos, autoevaluación y referencias en formato APA 7.ª edición. Los valores iniciales de cada calculadora reproducen los ejemplos de las clases.

## Escenas 3D interactivas

- **Globo terrestre** (Módulo I): gira el planeta, haz clic en cualquier lugar y obtén latitud, longitud, grados-minutos-segundos y huso/coordenadas UTM.
- **Simulador de vuelo** (Módulos I, II y III): un dron recorre el plan de vuelo, dispara las fotos y construye en vivo el traslape longitudinal y lateral, las estaciones de cámara, los puntos de enlace y los rayos homólogos de la aerotriangulación.
- **Nube LiDAR sintética en 360°** (Módulo II): clases, retornos múltiples, intensidad, elevación y escaneo simulado con dron.
- **MDT, MDS y MDS − MDT** (Módulo V): modelos 3D con exageración vertical, curvas de nivel, perfil topográfico y consulta de cotas.

- **Despegue, plan de vuelo y aterrizaje** (Módulo II): multirrotor, ala fija y VTOL, con galería de modelos profesionales y sus fichas.
- **Procesamiento simulado** (Módulo V): de las fotos al ortomosaico en 8 pasos, con los nombres de menú de Metashape, PIX4D, WebODM/ODM, DJI Terra e Inpho UASMaster.

Las escenas usan [three.js](https://threejs.org) (licencia MIT) y datos sintéticos generados en el navegador. Línea de costa del globo: Natural Earth (dominio público).

## Uso

Sitio estático (HTML, CSS y JavaScript, sin dependencias). Para verlo en local basta con abrir `index.html` o ejecutar:

```bash
python3 -m http.server
```

## Créditos

- Contenidos y desarrollo: **Ian Arias Carrasco**, analista geoespacial y piloto RPAS DGAC, relator del curso.
- Marca, logotipo y fotografías de clases: Aerocursos CG.
- Imágenes de terceros: Wikimedia Commons (dominio público, CC BY y CC BY-SA), con autoría y licencia indicadas en cada figura y en `referencias.html`.
- Tipografías: Maven Pro y Oxygen (SIL Open Font License).

Los valores de tarifas, rendimientos y precisiones son referenciales.
