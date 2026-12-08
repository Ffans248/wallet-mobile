<div align="center">

# 💳 Wallet Mobile

Aplicación móvil de billetera digital construida con **Expo**, **React Native** y **React Navigation**.

[![Expo](https://img.shields.io/badge/Expo-52-000020?logo=expo&logoColor=white)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/React_Native-0.76-20232A?logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-57.1%25-F7DF1E?logo=javascript&logoColor=000000)](https://developer.mozilla.org/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-0BSD-blue)](https://opensource.org/license/0bsd)

[Características](#-características) •
[Tecnologías](#-tecnologías) •
[Inicio rápido](#-inicio-rápido) •
[Estructura](#-estructura-del-proyecto) •
[Estado](#-estado-del-proyecto)

</div>

---

## 📱 Acerca del proyecto

**Wallet Mobile** es una interfaz móvil para una billetera digital. El proyecto presenta el flujo principal de una aplicación financiera:

- Pantalla de bienvenida
- Inicio de sesión
- Resumen de saldo
- Navegación por pestañas
- Historial de transacciones
- Perfil y opciones adicionales

Actualmente, el proyecto funciona como una **base visual** para integrar una API, autenticación real y persistencia de datos.

---

## ✨ Características

- Diseño adaptable para Android, iOS y web
- Navegación por pila y pestañas
- Interfaz de inicio de sesión
- Visualización de balance disponible
- Área de transacciones pendientes
- Iconos con Font Awesome
- Configuración de splash screen e iconos
- Ejemplo de módulo Expo multiplataforma

---

## 🧭 Navegación

```text
Inicio
  └── Inicio de sesión
       └── Aplicación principal
            ├── Inicio
            ├── Historial
            ├── Billetera
            ├── Más
            └── Perfil
```

### Pantallas principales

| Pantalla | Descripción |
|---|---|
| `HomeScreen` | Presentación inicial de la aplicación |
| `Login` | Formulario visual de usuario y contraseña |
| `Feed` | Balance, perfil y transacciones pendientes |
| `Wallet` | Sección de billetera |
| `History` | Sección de historial |
| `Profile` | Sección de perfil |
| `More` | Opciones adicionales |

> El inicio de sesión actual navega a la aplicación principal sin validar las credenciales.

---

## 🛠 Tecnologías

- **Expo 52**
- **React 18**
- **React Native 0.76**
- **React Navigation**
- **React Native Paper**
- **React Native Gesture Handler**
- **React Native Reanimated**
- **Font Awesome para React Native**
- **TypeScript** para el módulo de ejemplo

---

## 🚀 Inicio rápido

### Requisitos

- Node.js
- npm
- Expo Go, Android Studio o Xcode según la plataforma

### Instalación

```bash
git clone https://github.com/Ffans248/wallet-mobile.git
cd wallet-mobile
npm install
```

### Ejecutar el proyecto

```bash
npx expo start
```

También puedes iniciar directamente una plataforma:

```bash
npm run android
npm run ios
npm run web
```

---

## 📂 Estructura del proyecto

```text
wallet-mobile/
├── App.js                   # Componente raíz
├── index.js                 # Registro de la aplicación
├── navigate.js              # Navegación principal
├── app.json                 # Configuración de Expo
├── package.json             # Dependencias y scripts
├── assets/                  # Iconos y splash screen
├── sources/                 # Recursos visuales
├── screens/                 # Pantallas y navegación por pestañas
├── styles/                  # Estilos compartidos
└── modules/
    └── my-module/           # Ejemplo de módulo Expo
```

---

## 🔧 Configuración

La configuración principal está en `app.json`:

- Nombre: `wallet-mobile`
- Versión: `1.0.0`
- Orientación vertical
- Tema claro
- Nueva arquitectura de React Native habilitada
- Soporte para tabletas iOS
- Iconos de aplicación para Android y web

---

## 🧩 Módulo de ejemplo

La carpeta `modules/my-module` contiene un módulo de ejemplo de Expo con interfaz TypeScript y archivos de implementación para plataformas nativas y web. Actualmente no está integrado en las pantallas principales.

---

## 🗺 Próximas mejoras

- [ ] Validación de usuario y contraseña
- [ ] Integración con una API
- [ ] Persistencia segura de sesión
- [ ] Implementar historial de transacciones
- [ ] Agregar movimientos y acciones de billetera
- [ ] Pantalla de perfil editable
- [ ] Manejo de errores y estados de carga
- [ ] Pruebas automatizadas
- [ ] Protección de datos sensibles

---

## 📊 Lenguajes

- JavaScript: 57.1%
- Kotlin: 15.4%
- Swift: 14.1%
- TypeScript: 10.6%
- Ruby: 2.8%

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas.

1. Haz un fork del repositorio.
2. Crea una rama:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza tus cambios y confirma:

```bash
git commit -m "Agrega nueva funcionalidad"
```

4. Envía tu rama y abre un Pull Request.

---

## 📄 Licencia

El archivo `package.json` declara la licencia **0BSD**.
