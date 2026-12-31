<div align="center">

# Historial de Transacciones
**Módulo de consulta de movimientos para operadores bancarios**

[![Next.js 14](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-18181B?style=flat-square&logo=shadcnui&logoColor=white)](https://ui.shadcn.com/)

[🚀 Demo en vivo](https://historial-transacciones.vercel.app/) · [📄 Instrucciones del desafío](./instructions.md)

<img width="947" height="428" alt="image" src="https://github.com/user-attachments/assets/5079089f-7662-4c24-bcc1-126c67360b6b" />

</div>

---

## Resumen
Interfaz de consulta de transacciones para operadores internos de un banco digital. Permite buscar movimientos por múltiples criterios, navegar resultados paginados y exportar los datos filtrados a CSV con compatibilidad para Excel.

> **Datos y simulación de red:** el proyecto utiliza un dataset ficticio (sin información bancaria real), con un *delay* simulado de **600 ms** y **10 % de fallos aleatorios** para validar reintentos, estados vacíos y *skeleton loaders*.

---

## Stack tecnológico

| Capa | Tecnología | Uso en el proyecto |
| :--- | :--- | :--- |
| **Framework** | Next.js 14 (App Router) | Estructura de vistas y rutas |
| **Lenguaje** | TypeScript | Tipado estricto en registros, filtros y estados |
| **UI & Estilos** | Tailwind CSS, shadcn/ui | Componentes accesibles y diseño consistente |
| **Datos & Formato** | `Intl.NumberFormat`, CSV + BOM | Montos por moneda (`USD`, `EUR`, `CLP`, `BTC`) y exportación |
| **Estado & Persistencia** | URL *query params*, `localStorage` | Filtros compartibles y tamaño de página (`10`, `25`, `50`) |

---

## Funcionalidades clave
- **Tabla operativa:** fecha, descripción, tipo (`Crédito`, `Débito`), estado (`Completada`, `Pendiente`, `Fallida`), monto formateado y cuenta origen enmascarada con *tooltip* al *hover*.
- **Filtros y búsqueda:** búsqueda con *debounce* de **300 ms**; filtros por tipo, estado, moneda, rango de fechas y rango de montos sincronizados con la URL, más limpieza en un clic.
- **Paginación y exportación:** selector de filas por página persistido en `localStorage` y descarga CSV de la vista filtrada (encabezados en español, montos planos y moneda separada).
- **Resiliencia de UI:** *skeleton loader* en la carga inicial, conservación de datos previos al recargar, estado de error con reintento y estado vacío.

---

## Decisiones técnicas
- **URL como fuente de verdad para filtros:** facilita compartir o recargar una vista filtrada sin perder el contexto.
- **CSV con BOM y moneda separada:** evita que Excel rompa tildes o mezcle símbolos con cifras numéricas.
- **Simulación de red explícita:** permite demostrar manejo de latencia y errores sin depender de un *backend* externo.

---

## Inicio rápido

```bash
npm install
npm run dev
