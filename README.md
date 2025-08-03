# KidsFun Frontend - Angular Web Application

## 📋 Descripción

Esta es la aplicación web frontend de KidsFun, desarrollada en Angular 17. La aplicación consume las APIs del backend de KidsFun para proporcionar una interfaz web completa para la gestión de productos, eventos, waivers, chat y más.

## 🚀 Características

- **Autenticación JWT**: Sistema completo de login/registro con tokens
- **Gestión de Productos**: CRUD completo para productos con imágenes
- **Sistema de Likes y Comentarios**: Interacción social con productos
- **Gestión de Eventos**: Creación y administración de eventos
- **Sistema de Waivers**: Gestión de formularios de consentimiento
- **Chat en Tiempo Real**: Sistema de mensajería
- **Responsive Design**: Interfaz adaptativa para todos los dispositivos
- **Interceptores HTTP**: Manejo automático de errores y autenticación

## 🛠️ Tecnologías Utilizadas

- **Angular 17**: Framework principal
- **Angular Material**: Componentes de UI
- **RxJS**: Programación reactiva
- **TypeScript**: Tipado estático
- **Angular Flex Layout**: Layout responsive

## 📦 Instalación

### Prerrequisitos

- Node.js (versión 18 o superior)
- npm o yarn
- Angular CLI

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <repository-url>
   cd kidsfun_front
   ```

2. **Instalar dependencias**
   ```bash
   cd kidsfun-app
   npm install
   ```

3. **Configurar variables de entorno**
   
   Los archivos de entorno ya están configurados para usar la API de producción:
   - `src/environments/environment.ts` (desarrollo)
   - `src/environments/environment.prod.ts` (producción)

4. **Ejecutar en modo desarrollo**
   ```bash
   npm start
   ```

   La aplicación estará disponible en `http://localhost:4200`

## 🔧 Configuración

### Variables de Entorno

El proyecto usa las siguientes configuraciones:

```typescript
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'https://api.kidsfunyfiestasinfantiles.com/api',
  appName: 'KidsFun Web',
  version: '1.0.0'
};
```

### Configuración de la API

La aplicación está configurada para consumir las APIs del backend de KidsFun:

- **URL Base**: `https://api.kidsfunyfiestasinfantiles.com/api`
- **Autenticación**: JWT Bearer Token
- **Formato**: JSON

## 📁 Estructura del Proyecto

```
src/
├── app/
│   ├── components/          # Componentes reutilizables
│   ├── guards/             # Guards de autenticación
│   ├── interceptors/       # Interceptores HTTP
│   ├── models/             # Interfaces y tipos
│   ├── pages/              # Páginas principales
│   ├── services/           # Servicios de API
│   └── shared/             # Componentes compartidos
├── environments/           # Configuraciones de entorno
└── assets/                # Recursos estáticos
```

## 🔌 Servicios de API

### Servicios Disponibles

1. **AuthService**: Autenticación y gestión de usuarios
2. **ProductService**: Gestión de productos
3. **EventService**: Gestión de eventos
4. **WaiverService**: Gestión de waivers
5. **ChatService**: Sistema de chat
6. **LikeService**: Sistema de likes
7. **CommentaryService**: Sistema de comentarios

### Ejemplo de Uso

```typescript
import { ProductService } from './services/product.service';

constructor(private productService: ProductService) {}

// Obtener productos
this.productService.getProducts().subscribe(products => {
  console.log(products);
});

// Crear producto
const newProduct = {
  title: 'Nuevo Producto',
  description: 'Descripción del producto',
  price: 99.99,
  category: 'option1'
};

this.productService.createProduct(newProduct).subscribe(product => {
  console.log('Producto creado:', product);
});
```

## 🔐 Autenticación

### Login

```typescript
import { AuthService } from './services/auth.service';

constructor(private authService: AuthService) {}

login(username: string, password: string) {
  this.authService.login({ username, password }).subscribe({
    next: (response) => {
      console.log('Login exitoso');
      // El token se guarda automáticamente
    },
    error: (error) => {
      console.error('Error en login:', error);
    }
  });
}
```

### Protección de Rutas

```typescript
// En el routing
{ 
  path: 'admin', 
  component: AdminComponent, 
  canActivate: [AuthGuard] 
}
```

## 🚀 Despliegue

### Build de Producción

```bash
npm run build
```

### Despliegue en Servidor

1. Ejecutar el build de producción
2. Copiar los archivos de `dist/kidsfun-app/` al servidor web
3. Configurar el servidor para servir la aplicación Angular (SPA)

### Configuración de Nginx

```nginx
server {
    listen 80;
    server_name tu-dominio.com;
    root /var/www/kidsfun-app;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Configuración para APIs (si es necesario)
    location /api/ {
        proxy_pass https://api.kidsfunyfiestasinfantiles.com;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 📱 Funcionalidades Principales

### 1. Gestión de Productos
- Listado de productos con filtros
- Detalle de producto individual
- Creación y edición de productos
- Subida de imágenes
- Sistema de categorías

### 2. Sistema de Eventos
- Creación de eventos
- Gestión de fechas y ubicaciones
- Sistema de partners
- Publicación/despublicación

### 3. Waivers
- Creación de formularios de consentimiento
- Validación por QR
- Gestión de miembros de familia

### 4. Chat
- Salas de chat
- Mensajería en tiempo real
- Notificaciones de mensajes

### 5. Interacción Social
- Sistema de likes
- Comentarios en productos
- Contadores de interacciones

## 🔧 Desarrollo

### Comandos Útiles

```bash
# Servidor de desarrollo
npm start

# Build de desarrollo
npm run build

# Build de producción
npm run build --prod

# Tests
npm test

# Linting
ng lint
```

### Estructura de Componentes

Cada página principal tiene su propio componente:

- `HomeComponent`: Página principal
- `ServiceComponent`: Listado de servicios/productos
- `ProductDetailComponent`: Detalle de producto
- `ContactComponent`: Página de contacto
- `MobileAppComponent`: Información de la app móvil

## 🐛 Troubleshooting

### Problemas Comunes

1. **Error de CORS**
   - Verificar que la API esté configurada correctamente
   - Revisar las cabeceras de la API

2. **Error de Autenticación**
   - Verificar que el token esté presente en localStorage
   - Revisar la expiración del token

3. **Error de Build**
   - Limpiar cache: `npm cache clean --force`
   - Reinstalar dependencias: `rm -rf node_modules && npm install`

## 📞 Soporte

Para problemas o consultas:
- Revisar la documentación de la API: `https://api.kidsfunyfiestasinfantiles.com/docs`
- Verificar el estado de la API: `https://api.kidsfunyfiestasinfantiles.com/health`

## 📄 Licencia

Este proyecto es parte del sistema KidsFun y está bajo la licencia correspondiente. 