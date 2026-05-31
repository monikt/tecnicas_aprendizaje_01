# Contexto del Dataset: Predicción de Cubierta Forestal

Este documento contiene la información de fondo, el contexto ecológico y el diccionario de variables para el conjunto de datos de tipos de cubierta forestal en el Bosque Nacional Roosevelt.

---

## 1. Información Adicional y Propósito

El objetivo principal de este dataset es **predecir el tipo de cubierta forestal** real basándose exclusivamente en **variables cartográficas**. A diferencia de otros estudios ecológicos, este conjunto de datos *no incluye datos detectados remotamente* (como imágenes satelitales).

### Origen de los Datos
* **Determinación Real:** El tipo de cubierta forestal real para cada observación (correspondiente a una célula o cuadrícula de **30 x 30 metros**) se determinó a partir de los datos del *Sistema de Información de Recursos (RIS)* del Servicio Forestal de los Estados Unidos (USFS) Región 2.
* **Variables Independientes:** Se derivaron de datos obtenidos originalmente del *Servicio Geológico de los Estados Unidos (USGS)* y del *USFS*.
* **Estado de los Datos:** Los datos se presentan en **forma cruda (no escalados)**. Las variables cualitativas (como áreas de desequilibrio/silvestres y tipos de suelo) ya han sido codificadas en columnas binarias (`0` o `1`).

---

## 2. Área de Estudio y Contexto Ecológico

El área de estudio abarca **cuatro áreas silvestres** ubicadas en el **Bosque Nacional Roosevelt**, en el norte de Colorado. Estas áreas representan ecosistemas con *mínimas perturbaciones causadas por el hombre*, lo que significa que los tipos de cubierta forestal existentes reflejan principalmente procesos ecológicos naturales en lugar de prácticas de gestión forestal.

### Perfil de Elevación de las Áreas Silvestres
La topografía varía significativamente entre las áreas, lo que influye directamente en la vegetación:
1. **Neota (Área 2):** Probablemente tiene el valor de elevación medio **más alto** de las cuatro áreas.
2. **Rawah (Área 1) y Comanche Peak (Área 3):** Tienen un valor de elevación medio **intermedio/bajo**.
3. **Cache la Poudre (Área 4):** Registra el valor de elevación medio **más bajo** de todo el conjunto.

### Distribución de Especies Arbóreas Primarias
La elevación y las condiciones del terreno distribuyen las especies de la siguiente manera:
* **Neota:** Predomina el **Abeto/Abeto** (*Tipo 1*).
* **Rawah y Comanche Peak:** Su especie primaria es el **Pino de Lodgepole** (*Tipo 2*), seguido de *Abeto/Abeto* y *Álamo* (*Tipo 5*).
* **Cache la Poudre:** Tiende a albergar **Pino Ponderosa** (*Tipo 3*), **Abeto Douglas** (*Tipo 6*) y **Algodón/Sauce** (*Tipo 4*).

### Representatividad del Dataset
* **Casos Típicos:** Las áreas de **Rawah** y **Comanche Peak** son las más típicas y representativas del conjunto de datos general, debido a su balance en el surtido de especies y sus rangos en las variables predictoras (como la elevación).
* **Caso Único:** **Cache la Poudre** es considerada el área más única y diferenciada debido a su rango de elevación comparativamente bajo y a su composición de especies exclusiva.

---

## 3. Diccionario de Datos (Columnas del Dataset)

A continuación se detallan las columnas incluidas en el dataset, especificando su papel en el modelado, el tipo de dato y la presencia de valores nulos.

| Nombre de la Variable | Papel | Tipo | Descripción | Unidades | Valores Faltantes |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Elevación** | Característica | Entero | Elevación en metros sobre el nivel del mar | Metros | No |
| **Aspecto** | Característica | Entero | Aspecto en grados azimutales | Grados | No |
| **La pendiente** | Característica | Entero | Pendiente del terreno en grados | Grados | No |
| **Horizontal_Distance_To_Hidrología** | Característica | Entero | Distancia horizontal a las características hidrológicas más cercanas | Metros | No |
| **Vertical_Distance_To_Hidrología** | Característica | Entero | Distancia vertical a las características hidrológicas más cercanas | Metros | No |
| **Horizontal_Distance_To_Roadways** | Característica | Entero | Distancia horizontal a la carretera más cercana | Metros | No |
| **Categoría: Hillshade_9am** | Característica | Entero | Índice de sombreado a las 9:00 a.m. (solsticio de verano) | 0 a 255 | No |
| **Hillshade_Noon** | Característica | Entero | Índice de sombreado al mediodía (solsticio de verano) | 0 a 255 | No |
| **Hillshade_3pm** | Característica | Entero | Índice de sombreado a las 3:00 p.m. (solsticio de verano) | 0 a 255 | No |
| **Horizontal_Distance_To_Fire_Points** | Característica | Entero | Distancia horizontal a los puntos de ignición de incendios forestales más cercanos | Metros | No |
| **Wilderness_Área1** | Característica | Entero | Variable binaria (0 o 1): Presencia en Área Silvestre Rawah | Binario | No |
| **Suelo_Tipo1** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 1 | Binario | No |
| **Suelo_Tipo2** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 2 | Binario | No |
| **Suelo_Tipo3** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 3 | Binario | No |
| **Suelo_Tipo4** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 4 | Binario | No |
| **Suelo_Tipo5** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 5 | Binario | No |
| **Suelo_Tipo6** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 6 | Binario | No |
| **Suelo_Tipo7** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 7 | Binario | No |
| **Suelo_Tipo8** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 8 | Binario | No |
| **Suelo_Tipo9** | Característica | Entero | Variable binaria (0 o 1): Tipo de suelo 9 | Binario | No |

---
*Nota: Este archivo markdown ha sido formateado siguiendo las buenas prácticas de documentación técnica para proyectos de Ciencia de Datos y Machine Learning.*