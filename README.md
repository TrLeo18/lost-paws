# LostPaws

Aplicación móvil en **Flutter** para centralizar reportes de mascotas perdidas y encontradas en un mapa interactivo en tiempo real, facilitando su reencuentro con sus dueños.

## Capturas de pantalla

| Login | Registro | Mapa de reportes |
| :---: | :---: | :---: |
| <img src="screenshots/01-login.jpg" width="220" alt="Login"> | <img src="screenshots/02-registro.jpg" width="220" alt="Registro"> | <img src="screenshots/03-mapa.jpg" width="220" alt="Mapa de reportes"> |

| Marcadores en el mapa | Crear reporte (formulario) | Crear reporte (ubicación y fecha) |
| :---: | :---: | :---: |
| <img src="screenshots/03b-mapa-marcador.jpg" width="220" alt="Marcadores en el mapa"> | <img src="screenshots/04-crear-reporte-form.jpg" width="220" alt="Crear reporte formulario"> | <img src="screenshots/05-crear-reporte-mapa.jpg" width="220" alt="Crear reporte mapa"> |

| Detalle de publicación | Mis reportes | Editar reporte |
| :---: | :---: | :---: |
| <img src="screenshots/06-detalle-reporte.jpg" width="220" alt="Detalle de publicación"> | <img src="screenshots/07-mis-reportes.jpg" width="220" alt="Mis reportes"> | <img src="screenshots/08-editar-reporte.jpg" width="220" alt="Editar reporte"> |

| Confirmar rescate | Mi Perfil | Centro de Ayuda |
| :---: | :---: | :---: |
| <img src="screenshots/09-confirmar-rescate.jpg" width="220" alt="Confirmar rescate"> | <img src="screenshots/10-mi-perfil.jpg" width="220" alt="Mi Perfil"> | <img src="screenshots/11-centro-ayuda.jpg" width="220" alt="Centro de Ayuda"> |

## Funcionalidades

- **Registro e inicio de sesión**: autenticación con correo electrónico y contraseña mediante Firebase Auth, con verificación por correo, persistencia de sesión y recuperación/cambio de contraseña.
- **Publicación de reportes**: creación de reportes de mascotas perdidas o encontradas con foto (cámara o galería), especie, nombre, descripción, características, fecha/hora del suceso y ubicación GPS ajustable en un mini mapa.
- **Mapa interactivo**: visualización de reportes activos en tiempo real con marcadores diferenciados (perdida / encontrada), filtros (*Todos*, *Perdidos*, *Encontrados*, *Perros*, *Gatos*), búsqueda de zonas por nombre, controles de zoom y leyenda.
- **Detalle de reporte**: foto, descripción, características, fecha, distancia, mini mapa de la última ubicación y datos del publicador, con opciones para compartir o contactar (llamada / WhatsApp).
- **Gestión de reportes propios**: edición de reportes activos y confirmación de rescate (restringido al autor).
- **Perfil de usuario y Centro de Ayuda**: edición de datos personales y foto de perfil, contadores de reportes activos y mascotas reunidas, cambio de contraseña, guía de rescate y cierre de sesión.

## Pantallas

1. **Login / Registro**: autenticación y registro con verificación por correo electrónico y recuperación de contraseña.
2. **Mapa de reportes**: pantalla principal con ubicación del usuario, marcadores sincronizados en tiempo real con Cloud Firestore, filtros, búsqueda de zonas y menú de ubicación manual si el GPS no está disponible.
3. **Crear / Editar publicación**: formulario con foto, tipo de reporte/mascota, descripción, fecha y hora (no permite fechas futuras) y ubicación ajustable en mapa.
4. **Detalle de la publicación**: vista completa del reporte con mini mapa, botón de compartir y acciones según rol (contactar si es otro usuario; editar o marcar como rescatado si es el autor).
5. **Mis reportes y Perfil**: pestañas para administrar los reportes activos propios, confirmar rescates, revisar estadísticas personales y editar datos de usuario.
6. **Centro de Ayuda**: pasos recomendados al encontrar una mascota, líneas de ayuda/rescate (Perú) y datos de soporte.

## Arquitectura

La aplicación sigue el patrón **MVVM** con `Provider`:

- `lib/models/`: modelos de datos (`PetReportModel`, `UserModel`) con serialización desde/hacia Firestore.
- `lib/data/`: servicios de ubicación GPS, búsqueda de zonas, configuración de Firebase y nombres de colecciones.
- `lib/repositories/`: capa de acceso a Firebase (`AuthRepository`, `PetReportRepository`, `UserRepository`).
- `lib/viewmodels/`: estado y lógica de presentación de cada pantalla.
- `lib/views/`: pantallas y componentes de interfaz.
- `lib/utils/`: utilidades compartidas (formato de fechas, imágenes en base64, enlaces de llamada y WhatsApp).

## Base de datos (Cloud Firestore)

- `users/{uid}`: perfil del usuario (nombre, correo, teléfono, ubicación y foto).
- `pet_reports/{id}`: reportes de mascotas. Las imágenes se almacenan comprimidas (máx. 800 px) en base64 dentro del documento.
- Reglas de seguridad definidas en `firestore.rules`: solo usuarios autenticados pueden leer y únicamente el autor puede editar o eliminar su reporte.

## Tecnologías utilizadas

- **Flutter / Dart**
- **Provider** (gestión de estado / MVVM)
- **Firebase Authentication** (registro, verificación por correo, inicio de sesión y recuperación de contraseña)
- **Cloud Firestore** (base de datos en tiempo real)
- **flutter_map** + **OpenStreetMap** (mapa interactivo)
- **Nominatim** (búsqueda de zonas por nombre)
- **geolocator** (ubicación GPS con respaldo por IP)
- **image_picker** (cámara y galería)
- **url_launcher** (llamadas, WhatsApp, correo y SMS)

## Descargar APK

Puedes descargar e instalar la última versión compilada para Android directamente desde aquí:

- **[Descargar `lost-paws-v1.0.0.apk` (Android)](https://github.com/TrLeo18/lost-paws/releases/download/v1.0.0/lost-paws-v1.0.0.apk)**
- O ver todos los lanzamientos en **[Releases](https://github.com/TrLeo18/lost-paws/releases)**.

## Cómo ejecutar

1. Instalar Flutter (Dart 3.12 o superior) y Android Studio.
2. Clonar el repositorio y ejecutar `flutter pub get` en la raíz del proyecto.
3. Configurar Firebase con tu propio proyecto (Authentication por correo/contraseña y Cloud Firestore con `firestore.rules`):
   - Descarga tu `google-services.json` y colócalo en `android/app/google-services.json`.
   - Copia `lib/data/firebase_options.dart.example` como `lib/data/firebase_options.dart` y completa tus credenciales.
4. Ejecutar en un dispositivo Android físico o emulador con `flutter run`.
5. Generar APK: `flutter build apk --release`.
6. Pruebas: `flutter test`.
