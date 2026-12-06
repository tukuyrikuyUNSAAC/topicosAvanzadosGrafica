# Tópicos Avanzados en Computación Gráfica - UNSAAC

Repositorio oficial de trabajos, laboratorios y ejercicios prácticos desarrollados en el curso de **Tópicos Avanzados en Computación Gráfica** utilizando Python, NumPy y OpenCV mediante álgebra lineal aplicada.

---

## 📋 Índice de Tareas y Laboratorios

Haz clic en el botón **Abrir en Colab** correspondiente a cada tarea para visualizar el código ejecutable, los cálculos matriciales y los resultados gráficos directamente en el navegador:

| Tarea | Descripción del Proyecto | Enlace Directo (Modo Lector) | Estado |
| :--- | :--- | :---: | :---: |
| **Tarea 01** | **Homografía 2D y Proyección Perspectiva 3D → 2D**<br>• Corrección de perspectiva de un reloj mediante matriz de homografía $H$ ($3\times3$) y mapeo inverso.<br>• Transformación euclidiana 3D ($\mathbf{T}$), proyección perspectiva ($\mathbf{P}$), matriz intrínseca ($\mathbf{K}$) y matriz de cámara completa ($\mathbf{A}$) de una pirámide. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://google.com) | ✅ Completado |
| **Tarea 02** | **[Título de la Tarea 02]**<br>• *[Traslacion, rotacion, escala].*<br>• *[Textura y Tablero de Ajedrez].* | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1-BDu230aeatjy8w1Dt9wrtSRc1Ed8yQK) | ✅ Completado |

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

## 🛠️ Tecnologías Utilizadas
* **Python 3**
* **NumPy** (Cálculo matricial y álgebra lineal)
* **OpenCV (`cv2`)** (Lectura y manipulación básica de imágenes)
* **Matplotlib** (Visualización y trazado geométrico)
