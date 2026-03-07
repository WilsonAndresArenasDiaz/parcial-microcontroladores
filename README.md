# Primer Parcial - Sistemas Embebidos

## Parte Conceptual

### 1. Microcontroladores y Microprocesadores

**Microcontrolador:**
- Sistema completo en un chip (CPU + memoria + periféricos)
- Diseñado para tareas específicas en sistemas embebidos
- Bajo consumo y bajo costo
- Ejemplos: Arduino, PIC, ESP32

**Microprocesador:**
- Solo la CPU (requiere chips externos para memoria y E/S)
- Mayor potencia de procesamiento
- Usado en computadoras y servidores
- Ejemplos: Intel Core, AMD Ryzen

### 2. Arquitecturas Von Neumann y Harvard

**Von Neumann:**
- **Características:** Memoria única para datos e instrucciones, un solo bus
- **Ventajas:** Diseño simple, menor costo
- **Desventajas:** Cuello de botella (no puede acceder a datos e instrucciones simultáneamente)

**Harvard:**
- **Características:** Memorias separadas para datos e instrucciones, buses independientes
- **Ventajas:** Mayor velocidad, acceso simultáneo
- **Desventajas:** Mayor complejidad, mayor costo

**Diferencias principales:**
| Von Neumann | Harvard |
|-------------|---------|
| Memoria única | Memorias separadas |
| Un bus | Buses independientes |
| Menor velocidad | Mayor velocidad |
| Más simple | Más complejo |

### 3. Procesadores RISC y CISC

**RISC (Reduced Instruction Set Computer):**
- Instrucciones simples y de tamaño fijo
- Ejecución en un ciclo de reloj
- Menor consumo de energía
- Ejemplos: ARM, MIPS, RISC-V

**CISC (Complex Instruction Set Computer):**
- Instrucciones complejas y de tamaño variable
- Múltiples ciclos por instrucción
- Mayor densidad de código
- Ejemplos: x86 (Intel, AMD)

### 4. ARM (Advanced RISC Machine)

**¿Qué es?**
Arquitectura de procesadores tipo RISC de 32/64 bits, diseñada para bajo consumo y alto rendimiento.

**Características:**
- Bajo consumo energético
- Alta eficiencia
- Licenciable a terceros
- Amplio ecosistema de desarrollo

**Ventajas:**
- Ideal para dispositivos móviles y embebidos
- Bajo costo de implementación
- Gran variedad de fabricantes

**Uso actual:**
Más del 90% de los dispositivos móviles usan ARM. Presente en smartphones, tablets, microcontroladores, IoT, y ahora también en laptops (Apple M1/M2/M3).

### 5. Arquitectura de Arduino

La mayoría de las placas Arduino (como Uno) usan microcontroladores AVR de Atmel/Microchip.

**Características:**
- Arquitectura **Harvard modificada**
- Memoria Flash para programa
- Memoria SRAM para datos
- EEPROM para almacenamiento no volátil
- Periféricos integrados (GPIO, ADC, PWM, UART, SPI, I²C)
- Entorno de desarrollo sencillo (Arduino IDE)
- Open source (hardware y software)

### 6. PIC 16F887

Microcontrolador de Microchip, muy usado en educación.

**Arquitectura:** Harvard

**Características principales:**
- 8 bits
- 14 KB memoria Flash (programa)
- 368 bytes RAM
- 256 bytes EEPROM
- 35 pines de E/S
- Módulos: ADC (14 canales), comparadores, PWM, USART, I²C, SPI
- Frecuencia máxima: 20 MHz
- Juego de instrucciones RISC (35 instrucciones)
- Tecnología nanoWatt para bajo consumo

## Parte Experimental: Detección de puntos en el pulgar

![alt text](image.png)

## Parte de Diseño

### Planteamiento de solución para laboratorio inteligente

#### Contexto
Desarrollar una plataforma que permita:
1. Reconocer herramientas de laboratorio
2. Identificar personas y medir su velocidad de movimiento
3. Detectar movimientos rápidos o peligrosos
4. Desplegar información en web/móvil

---

### 1. Base de datos de elementos del laboratorio

#### 📸 Recolección de imágenes
```python
# Estructura de carpetas propuesta
laboratorio_db/
├── herramientas/
│   ├── osciloscopio/
│   │   ├── img001.jpg
│   │   ├── img002.jpg
│   │   └── ...
│   ├── multimetro/
│   ├── generador_funciones/
│   ├── fuente_poder/
│   └── analizador_espectro/
├── personas/
│   ├── estudiante1/
│   ├── profesor1/
│   └── visitante/
└── metadata.csv
## Parte de Diseño

### Planteamiento de solución para laboratorio inteligente

#### Contexto
Desarrollar una plataforma que permita:
1. Reconocer herramientas de un laboratorio de telecomunicaciones
2. Identificar personas y medir su velocidad de movimiento
3. Detectar movimientos rápidos o peligrosos
4. Desplegar información en web/móvil

---

### 1. Base de datos de elementos del laboratorio

#### Estructura de carpetas propuesta
laboratorio_db/
├── herramientas/
│ ├── osciloscopio/
│ │ ├── img001.jpg
│ │ ├── img002.jpg
│ │ └── ...
│ ├── multimetro/
│ ├── generador_funciones/
│ ├── fuente_poder/
│ └── analizador_espectro/
├── personas/
│ ├── estudiante1/
│ ├── profesor1/
│ └── visitante/
└── metadata.csv

text

#### Proceso de creación de la base de datos:
1. **Captura de imágenes**: Usar cámara RGB (1920x1080 mínimo) con diferentes ángulos e iluminación
2. **Anotación**: Etiquetar cada imagen con nombre del elemento y coordenadas
3. **Aumento de datos**: Rotación, escalado, brillo/contraste aleatorio
4. **Almacenamiento**: Formato TFRecord con metadata en CSV

---

### 2. Sistema clasificador con MediaPipe

#### Arquitectura del clasificador
```python
import mediapipe as mp
import tensorflow as tf
import cv2
import numpy as np

class ClasificadorLaboratorio:
    def __init__(self):
        # Inicializar MediaPipe
        self.mp_objectron = mp.solutions.objectron
        
        # Modelo CNN para herramientas
        self.modelo = tf.keras.Sequential([
            tf.keras.layers.Conv2D(32, (3,3), activation='relu', input_shape=(224,224,3)),
            tf.keras.layers.MaxPooling2D(2,2),
            tf.keras.layers.Conv2D(64, (3,3), activation='relu'),
            tf.keras.layers.MaxPooling2D(2,2),
            tf.keras.layers.Conv2D(128, (3,3), activation='relu'),
            tf.keras.layers.MaxPooling2D(2,2),
            tf.keras.layers.Flatten(),
            tf.keras.layers.Dense(512, activation='relu'),
            tf.keras.layers.Dense(10, activation='softmax')  # 10 herramientas
        ])
    
    def clasificar(self, imagen):
        """Clasifica herramientas en la imagen"""
        # Detectar objetos con MediaPipe
        results = self.objectron.process(imagen)
        
        herramientas = []
        if results.detected_objects:
            for obj in results.detected_objects:
                # Extraer región y clasificar
                bbox = obj.location_data.relative_bounding_box
                herramienta = self.modelo.predict(roi)
                herramientas.append(herramienta)
        
        return herramientas
3. Sistema de detección de velocidad
Cálculo de velocidad en tiempo real
python
class DetectorVelocidad:
    def __init__(self, fps=30):
        self.fps = fps
        self.posiciones = {}
        self.tiempos = {}
        
    def calcular_velocidad(self, persona_id, posicion_actual):
        """Calcula velocidad en m/s"""
        if persona_id in self.posiciones:
            # Calcular desplazamiento
            x_prev, y_prev = self.posiciones[persona_id]
            x_act, y_act = posicion_actual
            
            # Distancia en píxeles
            distancia = np.sqrt((x_act - x_prev)**2 + (y_act - y_prev)**2)
            
            # Convertir a metros (calibración: 1m = 100px)
            distancia_metros = distancia / 100
            
            # Calcular tiempo
            tiempo_actual = time.time()
            tiempo_previo = self.tiempos[persona_id]
            delta_t = tiempo_actual - tiempo_previo
            
            # Velocidad final
            velocidad = distancia_metros / delta_t if delta_t > 0 else 0
            
            return velocidad
        return 0
    
    def detectar_alerta(self, velocidad, umbral=1.5):
        """Detecta movimientos rápidos (>1.5 m/s)"""
        if velocidad > umbral:
            return {
                'alerta': '⚠️ Movimiento rápido detectado',
                'velocidad': velocidad,
                'umbral': umbral
            }
        return None
Implementación con MediaPipe Pose
python
# Detección de personas
mp_pose = mp.solutions.pose
pose = mp_pose.Pose(min_detection_confidence=0.5)

while cap.isOpened():
    success, frame = cap.read()
    results = pose.process(frame)
    
    if results.pose_landmarks:
        # Punto central (cadera)
        hip = results.pose_landmarks.landmark[23]
        x, y = int(hip.x * width), int(hip.y * height)
        
        # Calcular velocidad
        velocidad = detector.calcular_velocidad("persona1", (x, y))
        
        # Verificar alerta
        alerta = detector.detectar_alerta(velocidad)
        if alerta:
            cv2.putText(frame, alerta['alerta'], (x, y-50), 
                       cv2.FONT_HERSHEY_SIMPLEX, 1, (0,0,255), 3)
4. Despliegue en plataforma web/móvil
Arquitectura general
text
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Cámara   │───▶│ Backend  │───▶│ Base de  │
│          │    │ FastAPI  │    │ Datos    │
└──────────┘    └──────────┘    └──────────┘
                      │
                      ▼
               ┌──────────────┐
               │  WebSocket   │
               │  Tiempo real │
               └──────────────┘
                      │
            ┌─────────┴─────────┐
            ▼                   ▼
     ┌────────────┐      ┌────────────┐
     │ Web App    │      │ App Móvil  │
     │ Dashboard  │      │ Flutter    │
     └────────────┘      └────────────┘
Backend con FastAPI
python
from fastapi import FastAPI, WebSocket
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Configurar CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
)

@app.websocket("/ws/laboratorio")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    while True:
        # Recibir frame
        data = await websocket.receive_bytes()
        
        # Procesar con MediaPipe
        resultados = procesar_frame(data)
        
        # Enviar resultados
        await websocket.send_json({
            "herramientas": resultados['herramientas'],
            "velocidades": resultados['velocidades'],
            "alertas": resultados['alertas']
        })
App Móvil (Flutter) - Código básico
dart
import 'package:flutter/material.dart';
import 'package:camera/camera.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

class LaboratorioApp extends StatefulWidget {
  @override
  _LaboratorioAppState createState() => _LaboratorioAppState();
}

class _LaboratorioAppState extends State<LaboratorioApp> {
  late CameraController _camera;
  late WebSocketChannel _channel;
  
  @override
  void initState() {
    super.initState();
    _initCamera();
    _connectWebSocket();
  }
  
  void _connectWebSocket() {
    _channel = WebSocketChannel.connect(
      Uri.parse('ws://localhost:8000/ws/laboratorio'),
    );
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Lab. Telecomunicaciones')),
      body: Stack(
        children: [
          CameraPreview(_camera),
          StreamBuilder(
            stream: _channel.stream,
            builder: (context, snapshot) {
              if (snapshot.hasData) {
                final data = snapshot.data;
                return _buildOverlay(data);
              }
              return Container();
            },
          ),
        ],
      ),
    );
  }
  
  Widget _buildOverlay(data) {
    return Positioned(
      top: 20,
      left: 20,
      child: Container(
        padding: EdgeInsets.all(10),
        color: Colors.black54,
        child: Column(
          children: [
            Text('Herramientas: ${data['herramientas']}'),
            Text('Velocidad: ${data['velocidades']} m/s'),
            if (data['alertas'] != null)
              Text('⚠️ ALERTA', style: TextStyle(color: Colors.red)),
          ],
        ),
      ),
    );
  }
}
Dashboard Web (HTML/JavaScript)
html
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard Laboratorio</title>
    <style>
        body { font-family: Arial; margin: 20px; }
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .card { padding: 15px; border: 1px solid #ccc; border-radius: 5px; }
        .alerta { color: red; font-weight: bold; }
    </style>
</head>
<body>
    <h1>📡 Laboratorio de Telecomunicaciones</h1>
    
    <div class="grid">
        <div class="card">
            <h3>🔧 Herramientas Detectadas</h3>
            <div id="herramientas"></div>
        </div>
        
        <div class="card">
            <h3>👥 Personas</h3>
            <div id="personas"></div>
        </div>
        
        <div class="card">
            <h3>📊 Velocidades</h3>
            <canvas id="grafica"></canvas>
        </div>
        
        <div class="card">
            <h3>⚠️ Alertas</h3>
            <div id="alertas"></div>
        </div>
    </div>
    
    <script>
        const ws = new WebSocket('ws://localhost:8000/ws/laboratorio');
        
        ws.onmessage = (event) => {
            const data = JSON.parse(event.data);
            
            document.getElementById('herramientas').innerHTML = 
                data.herramientas.map(h => `<li>${h}</li>`).join('');
                
            document.getElementById('personas').innerHTML = 
                `Personas detectadas: ${data.personas}`;
                
            if (data.alertas) {
                document.getElementById('alertas').innerHTML += 
                    `<p class="alerta">⚠️ ${data.alertas}</p>`;
            }
        };
    </script>
</body>
</html>
5. Diagrama de flujo completo
text
                    ┌─────────────────┐
                    │   ENTRADA       │
                    │   Cámara (30fps)│
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  PREPROCESAMIENTO│
                    │  Redimensionar  │
                    │  Normalizar     │
                    └────────┬────────┘
                             │
             ┌───────────────┴───────────────┐
             ▼                               ▼
    ┌─────────────────┐             ┌─────────────────┐
    │   HERRAMIENTAS  │             │    PERSONAS     │
    │ MediaPipe Object│             │ MediaPipe Pose  │
    │    CNN Class    │             │ Seguimiento     │
    └─────────────────┘             └─────────────────┘
             │                               │
             └───────────────┬───────────────┘
                             │
                    ┌────────▼────────┐
                    │ POST-PROCESAMIENTO│
                    │ Fusionar datos  │
                    │ Generar alertas │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   DESPLIEGUE    │
                    ├────────┬────────┤
                    │ Web    │ Móvil  │
                    └────────┴────────┘
6. Resumen de tecnologías
Componente	Tecnología	Función
Visión artificial	MediaPipe	Detección de manos, poses, objetos
Clasificación	TensorFlow/Keras	CNN para herramientas
Backend	FastAPI	API REST + WebSocket
App Móvil	Flutter	Interfaz móvil
Web	HTML/JS	Dashboard
Base de datos	PostgreSQL	Almacenamiento
Tiempo real	WebSocket	Streaming
7. Conclusiones
La solución propuesta permite:

✅ Reconocimiento automático de herramientas del laboratorio

✅ Monitoreo de personas y cálculo de velocidad en tiempo real

✅ Detección de movimientos peligrosos (>1.5 m/s)

✅ Visualización en web y móvil con alertas instantáneas

✅ Arquitectura escalable y modular usando tecnologías modernas

Esta plataforma mejora la seguridad y gestión del laboratorio de telecomunicaciones mediante sistemas embebidos y visión por computadora.


## Parte Empírica

### Descripción
Implementación de un algoritmo sencillo que detecta y muestra únicamente los puntos de referencia (landmarks) del pulgar utilizando MediaPipe de Google.

**Fuente:** [Hand Landmarker Example](https://github.com/google-ai-edge/mediapipe-samples/blob/main/examples/hand_landmarker/python/hand_landmarker.ipynb)

---

### 1. Implementación del algoritmo

#### Código completo (Python)
```python
"""
Algoritmo para detectar y mostrar SOLO los puntos del pulgar
 usando MediaPipe Hands
"""

import cv2
import mediapipe as mp
import numpy as np
import os

class DetectorPulgar:
    def __init__(self):
        """Inicializar el detector de manos de MediaPipe"""
        # Inicializar MediaPipe Hands
        self.mp_hands = mp.solutions.hands
        self.mp_drawing = mp.solutions.drawing_utils
        self.mp_drawing_styles = mp.solutions.drawing_styles
        
        # Configurar el detector de manos
        self.hands = self.mp_hands.Hands(
            static_image_mode=False,      # Modo video
            max_num_hands=2,              # Máximo 2 manos
            min_detection_confidence=0.5,  # Confianza mínima
            min_tracking_confidence=0.5    # Confianza de seguimiento
        )
        
        # Índices de los puntos del pulgar según MediaPipe
        # 0: Muñeca
        # 1-4: Pulgar (1: base, 2: articulación, 3: articulación, 4: punta)
        # 5-8: Índice
        # 9-12: Medio
        # 13-16: Anular
        # 17-20: Meñique
        self.pulgar_indices = [1, 2, 3, 4]
        
        print("✅ Detector de pulgar inicializado")
    
    def procesar_frame(self, frame):
        """
        Procesa un frame y dibuja solo los puntos del pulgar
        
        Args:
            frame: Imagen BGR de OpenCV
        
        Returns:
            frame_anotado: Imagen con los puntos del pulgar dibujados
        """
        # Convertir BGR a RGB (MediaPipe usa RGB)
        frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        frame_rgb.flags.writeable = False
        
        # Procesar el frame
        results = self.hands.process(frame_rgb)
        
        # Volver a BGR para dibujar
        frame_rgb.flags.writeable = True
        frame_anotado = cv2.cvtColor(frame_rgb, cv2.COLOR_RGB2BGR)
        
        altura, ancho, _ = frame_anotado.shape
        
        # Si se detectan manos
        if results.multi_hand_landmarks:
            for idx_mano, hand_landmarks in enumerate(results.multi_hand_landmarks):
                
                # Determinar si es mano derecha o izquierda
                if results.multi_handedness:
                    handedness = results.multi_handedness[idx_mano].classification[0].label
                else:
                    handedness = "Desconocida"
                
                # Dibujar SOLO los puntos del pulgar
                for idx_punto in self.pulgar_indices:
                    # Obtener coordenadas del landmark
                    landmark = hand_landmarks.landmark[idx_punto]
                    x = int(landmark.x * ancho)
                    y = int(landmark.y * altura)
                    
                    # Dibujar círculo para el punto del pulgar
                    cv2.circle(frame_anotado, (x, y), 12, (0, 255, 0), -1)
                    
                    # Etiqueta del punto
                    cv2.putText(frame_anotado, f'P{idx_punto}', (x+15, y-15),
                               cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 255, 255), 2)
                
                # Dibujar líneas entre los puntos del pulgar
                for i in range(len(self.pulgar_indices)-1):
                    p1 = hand_landmarks.landmark[self.pulgar_indices[i]]
                    p2 = hand_landmarks.landmark[self.pulgar_indices[i+1]]
                    
                    x1 = int(p1.x * ancho)
                    y1 = int(p1.y * altura)
                    x2 = int(p2.x * ancho)
                    y2 = int(p2.y * altura)
                    
                    cv2.line(frame_anotado, (x1, y1), (x2, y2), (0, 255, 0), 3)
                
                # Mostrar información de la mano
                cv2.putText(frame_anotado, f'Mano: {handedness}', (10, 30),
                           cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)
                
                # Mostrar cantidad de puntos del pulgar detectados
                cv2.putText(frame_anotado, f'Puntos pulgar: {len(self.pulgar_indices)}', 
                           (10, 60), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 255, 255), 2)
        
        return frame_anotado
    
    def procesar_imagen(self, ruta_imagen, ruta_salida=None):
        """
        Procesa una imagen estática
        
        Args:
            ruta_imagen: Ruta de la imagen a procesar
            ruta_salida: Ruta donde guardar el resultado
        """
        # Cargar imagen
        imagen = cv2.imread(ruta_imagen)
        if imagen is None:
            print(f"❌ Error: No se pudo cargar la imagen {ruta_imagen}")
            return
        
        print(f"✅ Imagen cargada: {imagen.shape}")
        
        # Procesar imagen
        resultado = self.procesar_frame(imagen)
        
        # Guardar resultado
        if ruta_salida:
            cv2.imwrite(ruta_salida, resultado)
            print(f"✅ Resultado guardado en: {ruta_salida}")
        
        return resultado
    
    def procesar_video_tiempo_real(self):
        """
        Procesa video en tiempo real desde la cámara
        """
        # Iniciar captura de video
        cap = cv2.VideoCapture(0)
        
        if not cap.isOpened():
            print("❌ Error: No se pudo abrir la cámara")
            return
        
        print("✅ Cámara iniciada. Presiona 'ESC' para salir")
        print("✅ Mostrando SOLO los puntos del pulgar")
        
        while True:
            # Leer frame
            success, frame = cap.read()
            if not success:
                print("❌ Error al leer frame")
                break
            
            # Procesar frame
            frame_procesado = self.procesar_frame(frame)
            
            # Mostrar resultado
            cv2.imshow('Detector de Pulgar - MediaPipe', frame_procesado)
            
            # Salir con ESC
            if cv2.waitKey(1) & 0xFF == 27:  # ESC
                break
        
        # Liberar recursos
        cap.release()
        cv2.destroyAllWindows()
        print("✅ Procesamiento finalizado")


# ============================================
# EJEMPLO DE USO
# ============================================

if __name__ == "__main__":
    # Crear detector
    detector = DetectorPulgar()
    
    # Opción 1: Procesar video en tiempo real (cámara)
    print("\n📹 Opción 1: Video en tiempo real")
    print("¿Quieres usar la cámara? (s/n): ", end="")
    respuesta = input().lower()
    
    if respuesta == 's':
        detector.procesar_video_tiempo_real()
    else:
        # Opción 2: Procesar imagen estática
        print("\n🖼️ Opción 2: Imagen estática")
        
        # Crear carpeta para imágenes
        os.makedirs('imagenes', exist_ok=True)
        
        # Buscar o descargar imagen de ejemplo
        ruta_imagen = 'imagenes/mano_ejemplo.jpg'
        
        if not os.path.exists(ruta_imagen):
            print("Descargando imagen de ejemplo...")
            import urllib.request
            url = 'https://storage.googleapis.com/mediapipe-tasks/hand_landmarker/woman_hands.jpg'
            urllib.request.urlretrieve(url, ruta_imagen)
            print("✅ Imagen descargada")
        
        # Procesar imagen
        ruta_salida = 'imagenes/pulgar_detectado.jpg'
        detector.procesar_imagen(ruta_imagen, ruta_salida)
        
        print(f"\n📁 Resultado guardado en: {ruta_salida}")

        Landmarks de la mano según MediaPipe:

      8   12   16   20
      |   |    |    |
      7   11   15   19
      |   |    |    |
      6   10   14   18
      |   |    |    |
      5   9    13   17
       \  |    |   /
        \ |    |  /
         [4]  [3]
          |    |
          |    |
    4-----3-----2-----1-----0
    (Pulgar)

Índices:
0  → Muñeca
1  → Base del pulgar
2  → Articulación media del pulgar
3  → Articulación superior del pulgar
4  → Punta del pulgar
5-8 → Índice
9-12 → Medio
13-16 → Anular
17-20 → Meñique

✅ Nuestro algoritmo muestra SOLO los índices 1, 2, 3, 4 (pulgar)


cat >> README.md << 'EOF'

## 📸 Resultado de la Parte Empírica

### Imagen original vs Imagen procesada

| Imagen original | Pulgar detectado |
|----------------|------------------|
| ![Original](imagenes/mano_ejemplo.jpg) | ![Pulgar](imagenes/pulgar_detectado_final.jpg) |

### Puntos del pulgar detectados
- **P1 (Base)**: (332, 423)
- **P2 (1ra articulación)**: (372, 443)  
- **P3 (2da articulación)**: (412, 438)
- **P4 (Punta)**: (426, 415)

### Código utilizado
```python
# Detección de puntos del pulgar con MediaPipe Tasks
pulgar_indices = [1, 2, 3, 4]
for idx in pulgar_indices:
    landmark = hand_landmarks[idx]
    x, y = int(landmark.x * ancho), int(landmark.y * altura)
    cv2.circle(imagen, (x, y), 12, (0, 255, 0), -1)

```
  
![dedo](https://github.com/user-attachments/assets/b716d068-86a9-4a21-89e1-7bab45af0841)
