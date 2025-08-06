## Bank API

This is a simple API that allows you to create a bank account and deposit money into it.

## Structure

```
/bank-api/
├── src/
│   ├── config/           # Configuraciones (DB, variables entorno)
│   ├── controllers/      # Controladores (req/res)
│   ├── models/           # Modelos (ORM o definiciones)
│   ├── routes/           # Definición de rutas y endpoints
│   ├── services/         # Lógica de negocio y reglas
│   ├── middlewares/      # Middlewares (auth, errores, validaciones)
│   ├── repositories/     # Acceso a BD (opcional si no usas ORM)
│   ├── validations/      # Validaciones de inputs
│   ├── utils/            # Funciones auxiliares y helpers
│   └── tests/            # Tests unitarios e integración
├── .env.example          # Variables de entorno ejemplo
├── .gitignore
├── package.json
├── README.md
└── index.js (o app.js)   # Entrada principal del servidor
```

## Getting Started

To get the server running locally:

- Clone this repo
- **npm install** to install all required dependencies
- **npm start** to start the local server

### Backend framework goes here

- Node
- Express

### Deployment instructions

1.