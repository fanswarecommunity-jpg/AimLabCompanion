# AimLab Companion

Suite para Windows que ayuda a mejorar tu puntería con el mouse: curva de sensibilidad, telemetría en vivo de tu mano y análisis de videos con IA.

> **Aviso:** este proyecto es independiente y no está afiliado a Aim Lab, KovaaK's, RawAccel ni a ningún juego o anticheat. Los nombres pertenecen a sus respectivos dueños.

**Versión:** 1.0.0 · **Plataforma:** Windows 10/11 (x64) · **Licencia:** código disponible para ver, no libre (ver [LICENSE](LICENSE))

---

## Qué incluye

### Módulo 1: Motor de curva de ratón
- Ajusta la sensibilidad según la velocidad de tu mano, usando solo el movimiento del mouse (no mira la pantalla).
- Editor de curva en vivo con presets (Flat, Linear, Classic, Jump, Natural) y un *test pad* para probarla.
- Perfiles por aplicación (por nombre de ejecutable) y cambio de perfil con atajos de teclado.
- Importa y exporta perfiles compatibles con RawAccel.
- **Para aplicar la curva al mouse real se necesita el driver de RawAccel (opcional, se instala aparte).** Sin él, el resto de la app funciona igual.

### Módulo 2: Overlay en vivo
Ventana transparente, siempre visible y sin interacción (click-through), separada del juego. Nunca se engancha ni dibuja dentro de ningún proceso de juego.

- **Nivel A, telemetría de tu mano (cualquier juego):** velocidad, estabilidad, suavidad, overshoots, tendencia de fatiga y qué multiplicador está aplicando la curva en ese momento. Usa solo tu propio mouse (Raw Input).
- **Nivel B, feedback de pantalla (solo modo entrenamiento):** evalúa cómo vas (precisión de tracking, error del crosshair, precisión de flicks) únicamente en una lista de aim trainers permitidos (por defecto Aim Lab y KovaaK's). Si la ventana activa no está en la lista, la captura se detiene y muestra "Training mode off". Solo muestra puntajes, nunca posiciones de objetivos ni sugerencias de dónde apuntar.
- Posición, opacidad, tamaño y métricas configurables, con atajo para mostrar u ocultar.
- Las sesiones se guardan localmente (SQLite) con resumen y gráficos.

### Módulo 3: Analizador visual (IA, solo offline)
Analiza **videos ya grabados**, nunca captura en vivo. Genera un reporte con análisis de crosshair placement, errores de tracking, flicks con overshoot/undershoot y una línea de tiempo de errores con sugerencias de práctica.

---

## Fair Play

AimLab Companion está pensado para entrenar, no para dar ventaja.

**No hace:**
- Leer ni escribir la memoria de otros procesos.
- Inyectar DLLs ni enganchar (hook) ningún juego.
- Simular input (no es aimbot, triggerbot, recoil macro ni aim assist).
- Detectar enemigos o analizar la pantalla en tiempo real en juegos online.
- Enviar datos por internet.

**No te garantiza** que un anticheat lo acepte. Cada juego decide sus reglas, y algunos restringen drivers de terceros como RawAccel. Revisa las reglas de tu juego antes de usarlo en partidas online.

La app incluye una pestaña *Fair Play & Privacy* con esta información.

## Privacidad

Todo se ejecuta en tu PC. La app no envía telemetría ni datos a ningún servidor.

---

## Instalación

1. Ve a la pestaña **Releases** de este repositorio.
2. Descarga `AimLabCompanion-Setup.exe` y ejecútalo.
3. Abre AimLab Companion desde el menú Inicio o el acceso directo.

Windows SmartScreen o tu antivirus pueden avisar porque el ejecutable no está firmado. Si dudas, súbelo a [VirusTotal](https://www.virustotal.com) y revisa el resultado.

### RawAccel (opcional)

Solo necesitas RawAccel si quieres aplicar la curva al mouse real. Descárgalo **únicamente** de su repositorio oficial: https://github.com/a1xd/rawaccel (no uses otros sitios ni copias). La app no instala drivers por su cuenta.

---

## Compilar desde el código

Requisitos: .NET 8 SDK, Python 3.11, Inno Setup 6 y PowerShell.

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

El script ejecuta los tests, publica la app en un solo archivo, empaqueta el analizador y compila el instalador en `./dist/`.

Solo el ejecutable de un solo archivo:

```powershell
dotnet publish ./App/App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o ./dist/app
```

> Compilar es para uso personal según la licencia. No se permite redistribuir el resultado sin permiso.

## Estructura

```
/App          Aplicación WPF principal
/Overlay      Overlay y telemetría
/CurveEngine  Motor de curva e integración con RawAccel
/Analyzer     Analizador de videos (Python)
/Shared       Raw Input, SQLite y políticas Fair Play
/Tests        Pruebas xUnit y pytest
/Installer    Script del instalador (Inno Setup)
```

---

## Licencia

Este proyecto **no es de código abierto**. Puedes ver el código y descargar la app para uso personal no comercial, pero **no puedes copiarlo, modificarlo, redistribuirlo ni usarlo en otros proyectos sin permiso por escrito**. Los detalles están en [LICENSE](LICENSE).

## Contacto y permisos

Para pedir permiso, reportar un problema o hacer consultas: **fanswarecommunity@gmail.com**

Las pull requests no se aceptan sin acuerdo previo por escrito.

---

## English summary

AimLab Companion is a Windows suite for mouse-aim training: a mouse curve editor (RawAccel-compatible), a live hand-telemetry overlay, and an offline AI video analyzer. It never reads game memory, injects into games, or simulates input, and sends no data over the internet. Screen-based feedback runs only inside an allowlist of aim trainers.

This is **source-available, not open source**: you may view the code and download the app for personal non-commercial use, but you may not copy, modify, or redistribute it without written permission. See [LICENSE](LICENSE). Contact: fanswarecommunity@gmail.com
