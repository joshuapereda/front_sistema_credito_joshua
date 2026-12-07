# Sistema de Control de Créditos — Frontend

Aplicación web para que un negocio administre sus **ventas al contado y a crédito**: clientes, productos, compras, pagos y usuarios. Consume la API de [back_sistema_credito_joshua](https://github.com/joshuapereda/back_sistema_credito_joshua).

## Funcionalidades

- Inicio de sesión con JWT y renovación automática del token.
- Dashboard con saldo por cobrar, ventas del mes, compras pendientes, clientes, productos más vendidos y cobranzas.
- Gestión de clientes, productos, categorías y tipos de compra.
- Registro y detalle de compras, y registro de pagos.
- Tickets imprimibles de compras y pagos.
- Gestión de usuarios, roles y permisos.
- Modo día y noche.
- Formato peruano de fechas y moneda (S/).

## Tecnologías

| Área | Tecnología |
|---|---|
| Framework | Angular 22 (componentes standalone) |
| Lenguaje | TypeScript 6 |
| Estilos | Tailwind CSS 4 |
| Componentes | Angular Material, PrimeNG |
| Gráficos e íconos | Chart.js, Bootstrap Icons, PrimeIcons |
| Pruebas | Vitest |
| Gestor de paquetes | npm |

## Cómo levantar el proyecto

### Requisitos

- Node.js 22.22 o superior (o 24.15 o superior)
- El [backend](https://github.com/joshuapereda/back_sistema_credito_joshua) corriendo en `http://localhost:9600`

### Pasos

1. Levanta el backend siguiendo su README.
2. Clona este repositorio y entra en su carpeta.
3. Instala las dependencias:

```bash
npm install
```

4. Inicia la aplicación:

```bash
npm start
```

5. Abre `http://localhost:4200`.

### Iniciar sesión

El backend crea un usuario de prueba en su primer arranque. Sus datos están en la sección **Autenticación** del README del backend. En el campo de usuario se escribe el **correo**.

## Comandos

| Comando | Qué hace |
|---|---|
| `npm start` | Servidor de desarrollo |
| `npm test` | Pruebas unitarias |
| `npm run build` | Compilación de producción en `dist/` |

## Conexión con la API

La dirección del backend se define en `src/environments/`:

| Archivo | Se usa en | `apiUrl` |
|---|---|---|
| `environment.development.ts` | `npm start` | `http://localhost:9600` |
| `environment.ts` | `npm run build` | `/api` |

## Estructura

```
src/app/
├── core/          guards, interceptores, layout y servicios globales
├── shared/        componentes y validadores reutilizables
└── features/      una carpeta por módulo
    ├── auth/  dashboard/
    ├── compras/  pagos/  clientes/              Ventas
    ├── productos/  categorias/  tipos-compra/   Catálogo
    └── usuarios/  roles/  permisos/             Seguridad
```

Cada módulo tiene sus rutas, páginas y servicios, y se carga solo cuando se usa (lazy loading).

## Convenciones

- Todo standalone, sin `NgModule`.
- Archivos en kebab-case y clases en PascalCase.
- Lo que usa un solo módulo va en `features/<módulo>/`; lo que usan varios, en `shared/`.
- Los errores HTTP se muestran automáticamente con un interceptor.
- Los colores se usan mediante los tokens definidos en `src/styles.css`.
- Formato de código con Prettier: `npx prettier --write src`.

## Documentación

- [Historias de usuario](docs/historias-usuario.md)

## Limitaciones conocidas

- En la compilación de producción, `apiUrl` es `/api` y los servicios agregan otra vez `/api`. Para publicar la aplicación hay que corregir esa ruta.
