# 🚀 React Hooks Reference Guide

Una guía técnica y conceptual con las especificaciones y casos de uso de los **10 React Hooks más utilizados** en el desarrollo moderno de aplicaciones. Este documento sirve como manual de consulta rápida para entender *qué hace*, *cuándo usar* y *qué reglas aplican* a cada Hook sin distracciones de código.

---

## 📋 Tabla de Contenidos
1. [useState](#1-usestate)
2. [useEffect](#2-ueffect)
3. [useContext](#3-usecontext)
4. [useReducer](#4-usereducer)
5. [useCallback](#5-usecallback)
6. [useMemo](#6-usememo)
7. [useRef](#7-useref)
8. [useLayoutEffect](#8-uselayouteffect)
9. [useImperativeHandle](#9-useimperativehandle)
10. [useDebugValue](#10-usedebugvalue)

---

## 1. Gestión de Estado

### 1. `useState`
* **Categoría:** Estado local básico.
* **Descripción:** Añade memoria interna a los componentes funcionales. Permite almacenar datos que, al cambiar, fuerzan al componente (y a sus hijos) a renderizarse de nuevo para mostrar la información actualizada.
* **Especificaciones:**
  * Retorna un array con dos elementos: el **valor actual** del estado y una **función para actualizarlo**.
  * Puede recibir un valor inicial directo o una función de inicialización perezosa (*lazy initial state*) si el cálculo inicial es costoso.

### 2. `useReducer`
* **Categoría:** Estado local avanzado / Lógica compleja.
* **Descripción:** Una alternativa a `useState` que gestiona el estado mediante el patrón de diseño *Redux* (Acciones y Reductores). Centraliza las transiciones de estados complejos en una única función pura.
* **Especificaciones:**
  * Retorna el **estado actual** y un método **`dispatch`** para enviar acciones.
  * Recibe una función reductora `(state, action) => newState` y un estado inicial.
  * **Cuándo usar:** Cuando el siguiente estado depende estrictamente de múltiples variables del estado anterior o cuando la lógica de interacciones de la interfaz es muy compleja.

---

## 2. Ciclo de Vida y Efectos

### 3. `useEffect`
* **Categoría:** Efectos secundarios asíncronos.
* **Descripción:** Permite ejecutar código (peticiones HTTP, suscripciones a eventos, temporizadores) después de que el componente se ha renderizado en la pantalla. Reemplaza los métodos de clase `componentDidMount`, `componentDidUpdate` y `componentWillUnmount`.
* **Especificaciones:**
  * Recibe una función imperativa y un **array de dependencias**.
  * Si el array de dependencias está vacío `[]`, se ejecuta **solo una vez** al montar el componente.
  * Permite retornar una **función de limpieza** (*cleanup*), la cual se ejecuta antes de que el componente se desmonte o antes de volver a ejecutar el efecto para evitar fugas de memoria.

### 4. `useLayoutEffect`
* **Categoría:** Efectos secundarios síncronos / Manipulación visual.
* **Descripción:** Tiene exactamente la misma estructura que `useEffect`, pero se ejecuta de manera **síncrona** inmediatamente después de que React muta el DOM y **antes** de que el navegador dibuje los cambios en la pantalla.
* **Especificaciones:**
  * Bloquea visualmente el renderizado hasta que termina su ejecución.
  * **Cuándo usar:** Exclusivamente para realizar mediciones del DOM (calcular anchos, alturas, posiciones de elementos) y realizar ajustes visuales instantáneos, evitando que el usuario note un parpadeo (*flickering*).

---

## 3. Optimización y Rendimiento

### 5. `useMemo`
* **Categoría:** Almacenamiento en caché de valores (Memoización).
* **Descripción:** Guarda en memoria el **resultado de una función costosa** computacionalmente para que no se vuelva a calcular en cada ciclo de renderizado, a menos que sus variables de entrada cambien.
* **Especificaciones:**
  * Recibe una función que retorna un valor y un array de dependencias.
  * Si las dependencias no cambian entre renders, React salta la ejecución de la función y devuelve el valor que ya tenía guardado.
  * **Cuándo usar:** Para optimizar el rendimiento al procesar, filtrar o transformar grandes volúmenes de datos.

### 6. `useCallback`
* **Categoría:** Almacenamiento en caché de funciones.
* **Descripción:** En React, las funciones dentro de un componente se recrean desde cero en cada renderizado (cambian su referencia de memoria). `useCallback` guarda en caché la **instancia de la función misma** para mantener su referencia idéntica entre renderizados.
* **Especificaciones:**
  * Recibe la función inline y un array de dependencias.
  * **Cuándo usar:** Es indispensable cuando pasas funciones como propiedades (*props*) a componentes hijos que están optimizados con `React.memo`, evitando que dichos hijos se re-rendericen inútilmente.

---

## 4. Referencias y Ámbito

### 7. `useRef`
* **Categoría:** Persistencia de datos y Acceso al DOM.
* **Descripción:** Devuelve un objeto contenedor mutable cuya propiedad `.current` persiste durante todo el ciclo de vida del componente. Tiene dos propósitos: guardar una referencia directa a un elemento HTML real del DOM, o almacenar cualquier valor que necesites mantener pero **sin activar un re-render** cuando este cambie.
* **Especificaciones:**
  * Modificar `.current` **no** provoca que el componente se vuelva a dibujar.
  * Almacena valores de forma similar a las propiedades de una instancia de clase.

### 8. `useContext`
* **Categoría:** Estado global / Consumo de Contexto.
* **Descripción:** Permite a los componentes funcionales suscribirse a un Contexto de React de forma directa. Facilita compartir datos (como temas visuales, configuraciones de idioma o datos de usuario) a través de todo el árbol de componentes sin tener que pasar parámetros manualmente nivel por nivel (*prop-drilling*).
* **Especificaciones:**
  * Recibe un objeto de contexto (creado previamente con `React.createContext`).
  * El componente que usa `useContext` siempre se re-renderizará si el valor del proveedor (`Provider`) cambia.

---

## 5. Casos Especiales y Desarrollo

### 9. `useImperativeHandle`
* **Categoría:** Control de componentes hijos.
* **Descripción:** Modifica y personaliza de manera explícita la instancia/métodos que un componente hijo expone a un componente padre cuando este último utiliza una referencia (`ref`).
* **Especificaciones:**
  * Se debe usar obligatoriamente en combinación con `React.forwardRef`.
  * **Cuándo usar:** Para crear componentes de interfaz sumamente reutilizables (como reproductores de video, modales o inputs especializados) donde el padre necesita activar acciones internas del hijo de forma imperativa (ej. `.abrir()`, `.limpiar()`).

### 10. `useDebugValue`
* **Categoría:** Herramientas de desarrollo (Developer Tools).
* **Descripción:** Permite definir y mostrar etiquetas con estados internos personalizados e información de depuración dentro de las **React Developer Tools** del navegador.
* **Especificaciones:**
  * Se utiliza **únicamente dentro de Custom Hooks** (Hooks personalizados creados por el desarrollador).
  * No tiene ningún impacto ni funcionalidad en el entorno de producción.

---

## 📐 Reglas Fundamentales de los Hooks (Para recordar)
* **Solo en el nivel superior:** No llames Hooks dentro de bucles, condiciones o funciones anidadas. Siempre en la raíz de tu función.
* **Solo en funciones de React:** Solo se pueden mandar a llamar dentro de Componentes Funcionales de React o dentro de otros Custom Hooks.
