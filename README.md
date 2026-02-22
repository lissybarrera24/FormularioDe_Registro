# FormularioDe_Registro
App.js
import { useState } from "react";

function App() {
  const [nombre, setNombre] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [registro, setRegistro] = useState(false);

  // Esta es la funcion para validar el Email
  const validarEmail = (email) => /\S+@\S+\.\S+/.test(email);

  // Esta es la funcion para validar la contraseña
  const validarPassword = (password) => password.length >= 6;

  // Esta es la validacion del formulario en general
  const formularioValido =
    nombre.trim() !== "" &&
    validarEmail(email) &&
    validarPassword(password);

  const handleSubmit = (e) => {
    e.preventDefault();

    if (formularioValido) {
      setRegistro(true);
      setNombre("");
      setEmail("");
      setPassword("");
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100 p-4">
      <div className="bg-white shadow-lg rounded-xl p-8 w-full max-w-md">
        <h2 className="text-2xl font-bold mb-4 text-center">
          Registro de usuario
        </h2>

        {registro && (
          <p className="bg-green-100 text-green-700 p-2 rounded mb-4 text-center">
            ¡Registro exitoso! ¡Bienvenido, {nombre || "usuario"}!
          </p>
        )}

        <form onSubmit={handleSubmit} className="space-y-4">
          <input
            type="text"
            placeholder="Nombre de usuario"
            value={nombre}
            onChange={(e) => setNombre(e.target.value)}
            className="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-400"
          />

          <input
            type="email"
            placeholder="Correo electrónico"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            className="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-400"
          />

          <input
            type="password"
            placeholder="Contraseña (mínimo 6 caracteres)"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-400"
          />

          <button
            type="submit"
            disabled={!formularioValido}
            className={`w-full p-2 rounded text-white font-semibold transition ${
              formularioValido
                ? "bg-blue-600 hover:bg-blue-700"
                : "bg-gray-400 cursor-not-allowed"
            }`}
          >
            Registrar
          </button>
        </form>
      </div>
    </div>
  );
}

export default App;

Main.ts
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

Package.json
{
  "name": "formulario-registro",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.0.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.3.0",
    "vite": "^5.0.0"
  }
}
