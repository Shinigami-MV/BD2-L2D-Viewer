# BD2 L2D Viewer - Capacitor (Android App)

Esta rama prepara el proyecto para convertirlo en una app Android usando **Capacitor**.

## Objetivo

Crear una app ligera (solo el entorno/visor) donde el usuario pueda:
- Subir modelos Spine locales
- Descargar modelos (futuro)
- Guardarlos en el almacenamiento del dispositivo

## Estado actual

- ✅ Configuración base de Capacitor agregada
- ⏳ Pendiente: instalar dependencias y sincronizar
- ⏳ Pendiente: modificar el cargador de modelos para usar el sistema de archivos
- ⏳ Pendiente: UI para subir / gestionar modelos

## Cómo continuar (en tu PC)

1. Cambia a esta rama:
```bash
git checkout capacitor-app
```

2. Instala las dependencias del proyecto + Capacitor:
```bash
pnpm install
pnpm add @capacitor/core @capacitor/cli @capacitor/android @capacitor/filesystem @capacitor/app
```

3. Inicializa Capacitor (si no se ha hecho):
```bash
npx cap init
```
(Usa los valores del `capacitor.config.ts`)

4. Agrega la plataforma Android:
```bash
npx cap add android
```

5. Construye y sincroniza:
```bash
pnpm build
npx cap sync android
```

6. Abre en Android Studio:
```bash
npx cap open android
```

## Notas importantes

- Los assets pesados (`src/assets/spines`, audios, etc.) **no deben** ir embebidos en la APK.
- Hay que modificar el código para cargar modelos desde el filesystem del dispositivo.
- El plugin `@capacitor/filesystem` se usará para guardar y leer los modelos que el usuario suba.

## Próximos pasos sugeridos

1. Crear una carpeta de modelos del usuario (ej: `models/` en Documents o Data)
2. Agregar botón "Subir modelo" usando File Picker
3. Adaptar el `SpineViewer` para aceptar rutas locales
4. Implementar lista de modelos instalados
