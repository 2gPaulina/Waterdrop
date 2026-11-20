🚰 WaterDrop — Módulo de Reporte de Fugas
Aplicación móvil construida con Expo y Supabase para el reporte, captura fotográfica y geolocalización exacta de fugas de agua.

🎯 Objetivo General
Desarrollar una aplicación móvil para reportar fugas de agua potable y alcantarillado mediante fotografías y ubicación GPS, con el fin de facilitar las notificaciones y el seguimiento por parte de las autoridades correspondientes en el municipio de Pachuca de Soto.

🎯 Objetivos Específicos
- Diseñar una interfaz sencilla para el registro de reportes de fugas de agua.
- Implementar la captura de fotografías como evidencia de cada fuga reportada.
- Integrar la obtención de la ubicación GPS del lugar donde ocurre la fuga.
- Desarrollar el almacenamiento de los reportes generados por los usuarios.
- Mostrar a los usuarios el estado o historial de los reportes realizados.

👥 Integrantes
- Nombre 1: Angel Alexey Arreola Morales 2411123873
- Nombre 2: Paulina García Calderón 2411124025
- Nombre 3: Camilo Hernandez Hernandez 2411123878

🛠️ Herramientas y versiones utilizadas
- Node.js: v24.21.0
- Expo (SDK 58): expo 58.0.23
- Expo Router: 58.0.30
- React Native: 0.88.1
- TypeScript: 6.0.3
- Base de datos local: expo-sqlite 58.0.15
- Supabase (supabase-js): 2.119.0
- Otras librerías: expo-location 58.0.20, expo-image-picker 58.0.10, react-native-maps 1.29.11, @react-native-picker/picker 2.11.4, @react-native-async-storage/async-storage 2.2.0, @react-native-community/netinfo 12.0.1, expo-crypto 58.0.7, expo-file-system 58.0.13, expo-blob 58.0.3

🆕 Creación del proyecto
Para crear el proyecto base con Expo ejecuta:

npx create-expo-app@latest mi-app


🚀 Instalación rápida: Ejecuta el siguiente comando para instalar todas las librerías necesarias de un solo golpe:

npx expo install @supabase/supabase-async-storage @react-native-async-storage/async-storage @react-native-picker/picker expo-location expo-image-picker expo-blob react-native-maps


📦 Desglose de Dependencias y Uso
Si prefieres instalar cada módulo por separado o documentar el proyecto paso a paso:

⚡ 1. Base de Datos y Sesiones (Supabase)
Permite autenticar usuarios, sincronizar tablas y almacenar datos de forma persistente en el dispositivo.

npx expo install @supabase/supabase-async-storage @react-native-async-storage/async-storage


🎨 2. Componentes UI (Menú Desplegable)
Despliega los selectores nativos para definir el Tipo de fuga (Medidor, Tubería en calzada, etc.) y la Gravedad.

npx expo install @react-native-picker/picker


📍 3. Geolocalización por GPS
Gestiona los permisos del sistema y obtiene las coordenadas exactas de latitud y longitud en tiempo real.

npx expo install expo-location


📸 4. Cámara y Galería de Fotografías
Permite capturar imágenes de evidencia usando la cámara física del teléfono o seleccionarlas directamente desde la galería.

npx expo install expo-image-picker


⚡ 5. Procesamiento de Archivos (Blobs)
Transforma y optimiza las imágenes locales a formato Blob para enviarlas al bucket de Storage en Supabase de forma rápida.

npx expo install expo-blob


🗺️ 6. Mapa Interactivo Manual
Renderiza un mapa nativo donde el usuario puede verificar la ubicación obtenida por GPS o ajustar el punto exacto arrastrando el marcador.

npx expo install react-native-maps


🗄️ 7. Base de Datos Local (SQLite)
Guarda los reportes en el celular para que la app funcione sin internet y se sincronicen después con Supabase.

npx expo install expo-sqlite


📂 8. Ubicación y Archivos del Dispositivo
Complementa la geolocalización y permite guardar de forma permanente las fotos capturadas en el almacenamiento del teléfono.

npx expo install expo-location expo-file-system


⚡ 9. Resolución de Dependencias del Proyecto
Sincroniza y resuelve los conflictos de versiones entre librerías obsoletas o peer-dependencies heredadas al fusionar ramas en Expo y React Native.

npm install --legacy-peer-deps

▶️ Ejecución
Para iniciar el proyecto ejecuta:

npx expo start

Escanea el código QR con la app Expo Go en tu celular (en la misma red Wi-Fi) o presiona "a" para abrirlo en un emulador de Android.