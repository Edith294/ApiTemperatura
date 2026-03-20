# API Conversor de Temperaturas con Flask

API REST desarrollada con Python y Flask que convierte temperaturas entre Celsius y Fahrenheit.

## Tecnologías utilizadas

- Python
- Flask

## Estructura del proyecto
```
api_temperatura/
├── venv/
├── app.py
└── requirements.txt
```

## Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd api_temperatura
```

### 2. Crear y activar el entorno virtual
```bash
python -m venv venv
```

En Windows:
```bash
venv\Scripts\activate
```

En Linux/Mac:
```bash
source venv/bin/activate
```

### 3. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4. Ejecutar la aplicación
```bash
python app.py
```

El servidor correrá en: `http://127.0.0.1:5000`

## Endpoint disponible

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | /convertir-temperatura | Convierte entre Celsius y Fahrenheit |

## Prueba en Postman

**Método:** `POST`  
**URL:** `http://127.0.0.1:5000/convertir-temperatura`  
**Body → raw → JSON:**

De Celsius a Fahrenheit:
```json
{
  "valor": 100,
  "escala": "Celsius"
}
```

De Fahrenheit a Celsius:
```json
{
  "valor": 32,
  "escala": "Fahrenheit"
}
```

## Resultado esperado
```json
{
  "escala_original": "Celsius",
  "escala_resultado": "Fahrenheit",
  "resultado": 212.0,
  "valor_original": 100
}
```

## Capturas de pantalla

### Prueba en Postman

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c0a7c4a0-4155-44e3-8e0e-c213ab919487" />
<img width="1919" height="1079" alt="Captura de pantalla 2026-03-19 134955" src="https://github.com/user-attachments/assets/4f9ce241-1562-4762-9336-de7731130ecb" />

