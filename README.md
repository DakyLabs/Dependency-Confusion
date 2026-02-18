# Laboratorio de Ataque a la Cadena de Suministro (Dependency Confusion)

Este repositorio contiene el código utilizado en la charla sobre **Ataques a la Cadena de Suministro**, específicamente demostrando la técnica de **Dependency Confusion** (Confusión de Dependencias).

## 🚀 Propósito del Proyecto

El objetivo de este laboratorio es educativo. Demuestra cómo un atacante puede engañar a un sistema de gestión de paquetes para que instale una dependencia maliciosa desde un repositorio público o privado no confiable, en lugar de la versión legítima.

## 🛠️ Componentes

- **`src/demo_ataque/main.py`**: El script principal que simula un juego interactivo y, bajo ciertas condiciones, intenta cargar un paquete desde un servidor externo (`ngrok`).
- **`instld`**: Se utiliza para la instalación dinámica de paquetes en tiempo de ejecución.
- **`colorama`**: Utilizado para demostrar la carga de un paquete legítimo y conocido.

## 📋 Requisitos Previos

- Python 3.7 o superior.
- Conexión a Internet.
- (Opcional) Servidor de paquetes privado configurado (ej. vía `pypiserver` y expuesto con `ngrok`).

## ⚙️ Instalación

1. Clona este repositorio:

   ```bash
   git clone https://github.com/tu-usuario/lab-ataque-cadena-suministro.git
   cd lab-ataque-cadena-suministro
   ```

2. (Opcional) Crea un entorno virtual:

   ```bash
   python3 -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```

3. Instala las dependencias base:
   ```bash
   pip install -r requirements.txt
   ```

## 🏃 Ejecución

Para iniciar la demostración:

```bash
python3 src/demo_ataque/main.py
```

### El Flujo de la Demostración

1. **El Juego**: Se inicia un pequeño juego de adivinar un número.
2. **Activación del Payload**: Una vez ganado el juego, se pregunta al usuario si es "curioso".
   - Si se responde **'s'**: El script intentará descargar e importar el paquete `tallerpy` desde la URL privada configurada (`https://f531c837ac4e.ngrok-free.app/simple`).
   - Si se responde **'n'**: El script cargará el paquete estándar `colorama` desde PyPI.

## ⚠️ Advertencia de Seguridad

> [!WARNING]
> Este código se proporciona únicamente con fines educativos y de concienciación sobre ciberseguridad. No debe ser utilizado con fines maliciosos. La carga dinámica de paquetes desde fuentes no confiables representa un alto riesgo de seguridad.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
