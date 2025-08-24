# 🧑‍💻 Proyecto de Reconocimiento Facial con OpenCV

Este proyecto implementa un sistema de **reconocimiento facial** usando **Python** y **OpenCV**.  
Se utiliza el algoritmo **LBPH** (Local Binary Patterns Histograms) para identificar rostros en imágenes o en tiempo real con la cámara web.

---

## 🎯 Requisitos

Antes de ejecutar el proyecto, asegúrate de tener instalado:

- [Python 3.8+](https://www.python.org/downloads/)  
- [pip](https://pip.pypa.io/en/stable/installation/)  

---

## 📦 Instalación de librerías

Abre la terminal **CMD** en Windows (o Terminal en Linux/Mac) y ejecuta:

```bash
pip install opencv-contrib-python
pip install imutils
```

👉 Notas:
```bash
opencv-contrib-python incluye los algoritmos de reconocimiento facial (LBPH, EigenFaces, FisherFaces).
imutils facilita operaciones comunes de procesamiento de imágenes.
```
---

Para verificar la instalación:
```bash
python -m pip show opencv-contrib-python
python -m pip show imutils
```
---

📂 Estructura del proyecto
```bash
Reconocimiento Facial/
│── Data/                   # Carpeta con imágenes de las personas (una carpeta por persona)
│── capturandoRostros.py    # Script para capturar imágenes y crear dataset
│── entrenandoRF.py         # Script para entrenar el modelo
│── ReconocimientoFacial.py # Script para reconocimiento en tiempo real
│── modeloLBPHFace.xml      # Modelo entrenado (se genera después del entrenamiento)
```
---

⚙️ Uso

1️⃣ Capturar imágenes para entrenar
```bash
python capturandoRostros.py
```
📸 Esto abrirá la cámara y almacenará las imágenes en la carpeta Data/.

---

2️⃣ Entrenar el modelo
```bash
python entrenandoRF.py
```
⚡ Esto generará el archivo modeloLBPHFace.xml.

3️⃣ Reconocimiento en tiempo real
```bash
python ReconocimientoFacial.py
```
👀 Esto abrirá la cámara y reconocerá los rostros.

---

🧠 Algoritmo utilizado

Se utiliza LBPH (Local Binary Patterns Histograms) porque:
✔️ Es más robusto ante cambios de iluminación.
✔️ Funciona bien con diferentes expresiones faciales.
✔️ Es sencillo de entrenar y rápido en ejecución.

---

📌 Notas importantes

Usa buena iluminación al capturar imágenes.

Entre más imágenes captures de cada persona, mejor será el reconocimiento.

🛠️ Flujo del proyecto
```bash 
graph TD;
    A[📸 Captura de rostros] --> B[📂 Dataset en /Data]
    B --> C[🧑‍🏫 Entrenamiento con LBPH]
    C --> D[🤖 Modelo entrenado modeloLBPHFace.xml]
    D --> E[👀 Reconocimiento en tiempo real]
```



