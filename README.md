# agrinho---sustentabilidade2026// App.js
import React from "react";
import "./App.css";

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <h1>Agrinho 2026 - AgroApp</h1>
        <p>
          Cuidando do solo, unindo grandes e pequenos agricultores com
          consciência e lucro sustentável.
        </p>
        <button className="main-button">Começar</button>
      </header>
    </div>
  );
}

export default App;
/* App.css */
.App {
  text-align: center;
  background-color: #e0f7fa; /* light cyan */
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  color: #004d40; /* teal escuro */
  font-family: "Segoe UI", sans-serif;
}

.App-header h1 {
  color: #0288d1; /* blue */
}

.App-header p {
  color: #00796b; /* teal */
}

.main-button {
  background-color: #00acc1; /* cyan */
  border: none;
  padding: 12px 24px;
  margin-top: 20px;
  border-radius: 8px;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s;
}

.main-button:hover {
  background-color: #00838f; /* teal mais escuro */
}
