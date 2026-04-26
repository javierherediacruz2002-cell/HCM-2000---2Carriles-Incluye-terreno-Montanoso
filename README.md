# Programa de Cálculo de Nivel de Servicio (LOS) para Carreteras de Dos Carriles - HCM 2000

Este proyecto contiene una herramienta en Python con Streamlit para automatizar el cálculo del Nivel de Servicio (LOS) en carreteras de dos carriles, siguiendo la metodología del Capítulo 15 del Highway Capacity Manual (HCM 2000).

## Requisitos Previos
- Python 3.8 o superior.

## Instalación y Configuración

A continuación se detallan los pasos para preparar el entorno de ejecución en tu máquina local.

### 1. Crear un entorno virtual (Recomendado)
Es una buena práctica usar un entorno virtual para aislar las dependencias del proyecto. Abre una terminal (o PowerShell) en la carpeta del proyecto y ejecuta:

```powershell
python -m venv venv
```

### 2. Activar el entorno virtual
Dependiendo de tu sistema operativo, activa el entorno:
- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\activate
  ```
- **Windows (Command Prompt):**
  ```cmd
  .\venv\Scripts\activate.bat
  ```
- **macOS/Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. Instalar las dependencias
Una vez activado el entorno, instala las librerías necesarias ejecutando:

```powershell
pip install -r requirements.txt
```

### 4. Ejecutar la aplicación
Para iniciar la aplicación de Streamlit, ejecuta el siguiente comando:

```powershell
streamlit run app.py
```

Esto abrirá automáticamente la interfaz web en tu navegador predeterminado (usualmente en `http://localhost:8501`).
