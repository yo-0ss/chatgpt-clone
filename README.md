# 🤖 ChatGPT Clone

Clon de ChatGPT hecho con **React** que conversa con un modelo de IA **local** a través de [Ollama](https://ollama.com/), sin APIs de pago. Muestra las respuestas en tiempo real (streaming) y guarda el historial de chats. Proyecto final del Módulo 7 de mi formación en DEV.F Master Frontend Assisted with AI.

## ✨ Funcionalidades

- **Chat con IA local:** consume la API de Ollama con `fetch` y el modelo `deepseek-r1:1.5b`.
- **Respuestas en streaming:** el texto aparece mientras se genera, con un indicador de carga.
- **Historial de chats:** el botón "Nuevo chat" guarda la conversación y la lista en la barra lateral, con persistencia en `localStorage`.
- **Formulario validado** con React Hook Form y Yup (entre 2 y 200 caracteres).
- **Estado global** con Context API y `useReducer`.
- **Interfaz estilo ChatGPT** con Tailwind CSS.

## ⚙️ Requisitos previos

- [Node.js](https://nodejs.org/)
- [Ollama](https://ollama.com/) instalado y corriendo en tu computadora

> **Importante:** esta app llama a Ollama en `localhost`, por lo que solo funciona en local y no se puede publicar como sitio web.

## 🚀 Instalación y ejecución

1. Instala Ollama y descarga el modelo (solo la primera vez, pesa alrededor de 1 GB):

   ```bash
   ollama pull deepseek-r1:1.5b
   ```

2. Comprueba que Ollama esté corriendo abriendo `http://localhost:11434` en el navegador (debe decir "Ollama is running"). Si no responde, ejecuta en una terminal:

   ```bash
   ollama serve
   ```

3. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/yo-0ss/chatgpt-clone.git
   cd chatgpt-clone
   npm install
   ```

4. Inicia la app:

   ```bash
   npm run dev
   ```

5. Abre el link que muestra la terminal, normalmente `http://localhost:5173`.

## 🛠️ Tecnologías

`React 19` `Vite` `Tailwind CSS` `Ollama` `Context API` `React Hook Form` `Yup` `JavaScript`

## 📁 Estructura

```
src/
├── api/
│   └── useOllamaHook.js     # Hook que consume Ollama y procesa el streaming
├── components/
│   ├── MessageForm.jsx      # Formulario con validación
│   └── History.jsx          # Barra lateral con el historial
├── context/
│   └── global-context.jsx   # Estado global (reducer) y localStorage
├── App.jsx                  # Ventana de chat
└── main.jsx
```

## ⚠️ Limitaciones

- Requiere tener Ollama instalado y el modelo descargado.
- Usa un modelo pequeño (1.5B parámetros) pensado para equipos modestos, por lo que sus respuestas son limitadas.
- Al ser un modelo pequeño, puede mezclar español e inglés o dar respuestas imprecisas.
- El historial guarda y lista los chats anteriores, pero aún no permite reabrirlos.
