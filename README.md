# Tópicos Avanzados en Computación Gráfica - UNSAAC

Repositorio oficial de trabajos, laboratorios y ejercicios prácticos desarrollados en el curso de **Tópicos Avanzados en Computación Gráfica** utilizando Python, NumPy y OpenCV mediante álgebra lineal aplicada.

---

## 📋 Índice de Tareas y Laboratorios

Haz clic en el botón **Abrir en Colab** correspondiente a cada tarea para visualizar el código ejecutable, los cálculos matriciales y los resultados gráficos directamente en el navegador:

| Tarea | Descripción del Proyecto | Enlace Directo (Modo Lector) | Estado |
| :--- | :--- | :---: | :---: |
| **Tarea 01** | **Homografía 2D y Proyección Perspectiva 3D → 2D**<br>• Corrección de perspectiva de un reloj mediante matriz de homografía $H$ ($3\times3$) y mapeo inverso.<br>• Transformación euclidiana 3D ($\mathbf{T}$), proyección perspectiva ($\mathbf{P}$), matriz intrínseca ($\mathbf{K}$) y matriz de cámara completa ($\mathbf{A}$) de una pirámide. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://google.com) | ✅ Completado |
| **Tarea 02** | **Transformaciones Gométricas**<br>• *[Traslacion, rotacion, escala].*<br>• *[Textura y Tablero de Ajedrez].* | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1-BDu230aeatjy8w1Dt9wrtSRc1Ed8yQK) | ✅ Completado |
| **Tarea 03** | **Curvas y Superficies 3D (Revolución y Bézier Bicúbica)**<br>• Generación de mallas 3D por revolución a partir de perfiles vectoriales 2D (SVG).<br>• Modelado interactivo de superficies de Bézier bicúbicas de 16 puntos de control (Cúpula y Silla de Montar) mediante el algoritmo de De Casteljau. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1OLy6_mJfgdnipHbbrmF0dLNhMQRl9VEC?usp=sharing) | ✅ Completado |

---

## 🧠 Detalle de la Tarea 01

El cuaderno de Google Colab de la **Tarea 01** está estructurado en dos bloques principales desarrollados paso a paso con operaciones matriciales puras:

1. **Parte 1: Corrección de Perspectiva (Reloj Circular)**
   * Ubicación manual de puntos de referencia en las posiciones de las 12, 3, 6 y 9 horas.
   * Resolución del sistema lineal $A \cdot h = b$ para obtener la matriz de homografía $\mathbf{H}$ ($3\times3$).
   * Reconstrucción geométrica mediante coordenadas homogéneas y mapeo inverso ($\mathbf{H}^{-1}$).
   * Verificación visual mediante trazado de circunferencia guía y puntos de control.

2. **Parte 2: Modelo de Cámara Pinhole y Proyección 3D a 2D (Pirámide)**
   * **3.1:** Definición de vértices de la pirámide en coordenadas homogéneas 3D ($\mathbf{M_p}$ de $4\times5$).
   * **3.2:** Transformación rígida (rotación $R_x \cdot R_y \cdot R_z$ y traslación) al sistema de coordenadas de la cámara ($\mathbf{M} = \mathbf{T}\mathbf{M_p}$).
   * **3.3:** Proyección en perspectiva hacia el plano focal ($\mathbf{m}$ de $3\times5$).
   * **3.4:** Transformación afín a coordenadas de píxeles mediante matriz intrínseca ($\mathbf{w} = \mathbf{K}\mathbf{m}$).
   * **3.5:** Unificación en matriz completa de proyección ($\mathbf{A} = \mathbf{K}\mathbf{P}\mathbf{T}$).
   * **3.6:** Renderizado 2D de aristas y vértices etiquetados ($p_1$ a $p_5$).

---

## 🧠 Detalle de la Tarea 02

El cuaderno de Google Colab de la **Tarea 02** está estructurado en los siguientes bloques desarrollados paso a paso:

1. **Parte 1: Trandormaciones Geometricas**
   * *[Paso o algoritmo implementado 1].*
   * *[Paso o algoritmo implementado 2].*
   * *[Resultados o verificación visual].*

2. **Parte 2: Estiramiento cambio de color tablero**
   * *[Paso o algoritmo implementado 1].*
   * *[Paso o algoritmo implementado 2].*

---

## 🧠 Detalle de la Tarea 03

El cuaderno de Google Colab de la **Tarea 03** implementa modelado paramétrico de curvas y superficies en **WebGL Nativo**:

1. **Ejercicio 1: Tres Curvas SVG y su Transformación a 3D**
   * Extracción de perfiles bidimensionales mediante trazados vectoriales SVG (`M`, `L`, `C`).
   * Generación de sólidos de revolución mediante rotación alrededor del eje vertical para tres modelos: **columna clásica**, **cohete espacial** y **hongo**.

2. **Ejercicio 2: Superficie Bézier Bicúbica — Cúpula (16 Puntos de Control)**
   * Evaluación paramétrica mediante interpolación bilineal recursiva (algoritmo de **De Casteljau**) sobre una malla de control de $4 \times 4$ puntos.
   * Cálculo de normales por vértice, iluminación difusa y visualización de la red de control y puntos de anclaje.

3. **Ejercicio 3: Superficie Bézier Bicúbica — Silla de Montar (16 Puntos de Control)**
   * Construcción de un paraboloide hiperbólico mediante la configuración alternada de alturas en los 16 puntos de control.
   * Renderizado interactivo 3D con rotación libre y zoom desde el navegador.

---

## 🛠️ Tecnologías Utilizadas
* **Python 3**
* **NumPy** (Cálculo matricial y álgebra lineal)
* **OpenCV (`cv2`)** (Lectura y manipulación básica de imágenes)
* **Matplotlib** (Visualización y trazado geométrico)
* **WebGL / HTML5 Canvas** (Renderizado gráfico interactivo en 3D)
Usa el código con precaución.
(Nota: También limpié el enlace suelto que estaba pegado al final de la sección de la Tarea 01 para que quede dentro del botón azul de la Tarea 03 en la tabla).
Si deseas completar también los espacios entre corchetes de la Tarea 02 ([Nombre del Bloque 1], etc.) o actualizar el enlace https://google.com de la Tarea 01 con su link real de Colab, pásame esos datos y te lo dejo 100% pulido.
Probar sin personalización

---

## 🧠 Detalle de la Tarea 01

El cuaderno de Google Colab de la **Tarea 01** está estructurado en dos bloques principales desarrollados paso a paso con operaciones matriciales puras:

1. **Parte 1: Corrección de Perspectiva (Reloj Circular)**
   * Ubicación manual de puntos de referencia en las posiciones de las 12, 3, 6 y 9 horas.
   * Resolución del sistema lineal $A \cdot h = b$ para obtener la matriz de homografía $\mathbf{H}$ ($3\times3$).
   * Reconstrucción geométrica mediante coordenadas homogéneas y mapeo inverso ($\mathbf{H}^{-1}$).
   * Verificación visual mediante trazado de circunferencia guía y puntos de control.

2. **Parte 2: Modelo de Cámara Pinhole y Proyección 3D a 2D (Pirámide)**
   * **3.1:** Definición de vértices de la pirámide en coordenadas homogéneas 3D ($\mathbf{M_p}$ de $4\times5$).
   * **3.2:** Transformación rígida (rotación $R_x \cdot R_y \cdot R_z$ y traslación) al sistema de coordenadas de la cámara ($\mathbf{M} = \mathbf{T}\mathbf{M_p}$).
   * **3.3:** Proyección en perspectiva hacia el plano focal ($\mathbf{m}$ de $3\times5$).
   * **3.4:** Transformación afín a coordenadas de píxeles mediante matriz intrínseca ($\mathbf{w} = \mathbf{K}\mathbf{m}$).
   * **3.5:** Unificación en matriz completa de proyección ($\mathbf{A} = \mathbf{K}\mathbf{P}\mathbf{T}$).
   * **3.6:** Renderizado 2D de aristas y vértices etiquetados ($p_1$ a $p_5$).

---

## 🧠 Detalle de la Tarea 02

El cuaderno de Google Colab de la **Tarea 02** está estructurado en los siguientes bloques desarrollados paso a paso:

1. **Parte 1: [Nombre del Bloque 1]**
   * *[Paso o algoritmo implementado 1].*
   * *[Paso o algoritmo implementado 2].*
   * *[Resultados o verificación visual].*

2. **Parte 2: [Nombre del Bloque 2]**
   * *[Paso o algoritmo implementado 1].*
   * *[Paso o algoritmo implementado 2].*

---

## 🧠 Detalle de la Tarea 03

El cuaderno de Google Colab de la **Tarea 03** implementa modelado paramétrico de curvas y superficies en **WebGL Nativo**:

1. **Ejercicio 1: Tres Curvas SVG y su Transformación a 3D**
   * Extracción de perfiles bidimensionales mediante trazados vectoriales SVG (`M`, `L`, `C`).
   * Generación de sólidos de revolución mediante rotación alrededor del eje vertical para tres modelos: **columna clásica**, **cohete espacial** y **hongo**.

2. **Ejercicio 2: Superficie Bézier Bicúbica — Cúpula (16 Puntos de Control)**
   * Evaluación paramétrica mediante interpolación bilineal recursiva (algoritmo de **De Casteljau**) sobre una malla de control de $4 \times 4$ puntos.
   * Cálculo de normales por vértice, iluminación difusa y visualización de la red de control y puntos de anclaje.

3. **Ejercicio 3: Superficie Bézier Bicúbica — Silla de Montar (16 Puntos de Control)**
   * Construcción de un paraboloide hiperbólico mediante la configuración alternada de alturas en los 16 puntos de control.
   * Renderizado interactivo 3D con rotación libre y zoom desde el navegador.

---
## 🛠️ Tecnologías Utilizadas
* **Python 3**
* **NumPy** (Cálculo matricial y álgebra lineal)
* **OpenCV (`cv2`)** (Lectura y manipulación básica de imágenes)
* **Matplotlib** (Visualización y trazado geométrico)
