# Luis Carlos Lima Pérez - 0907-23-20758

# HelloWorld - Hola Mundo en 5 Lenguajes Poco Comunes

Proyecto que contiene un "¡Hola Mundo!" implementado en 5 lenguajes de programación poco comunes.

## Estructura del Proyecto

```
HelloWorld/
├── haskell/
│   └── HolaMundo.hs        # Haskell - Funcional puro
├── elixir/
│   └── hola_mundo.exs       # Elixir - Funcional concurrente
├── crystal/
│   └── hola_mundo.cr         # Crystal - Compilado tipo Ruby
├── nim/
│   └── hola_mundo.nim        # Nim - Multi-paradigma
├── cobol/
│   └── hola_mundo.cob        # COBOL - Lenguaje histórico
└── README.md
```

## Cómo Compilar y Ejecutar

### 1. Haskell
```bash
cd haskell
ghc HolaMundo.hs -o HolaMundo
./HolaMundo
```
> **Instalar:** [https://www.haskell.org/ghcup/](https://www.haskell.org/ghcup/)

### 2. Elixir
```bash
cd elixir
elixir hola_mundo.exs
```
> **Instalar:** [https://elixir-lang.org/install.html](https://elixir-lang.org/install.html)

### 3. Crystal
```bash
cd crystal
crystal run hola_mundo.cr
```
> **Instalar:** [https://crystal-lang.org/install/](https://crystal-lang.org/install/)

### 4. Nim
```bash
cd nim
nim compile --run hola_mundo.nim
```
> **Instalar:** [https://nim-lang.org/install.html](https://nim-lang.org/install.html)

### 5. COBOL
```bash
cd cobol
cobc -x hola_mundo.cob
./hola_mundo
```
> **Instalar (GnuCOBOL):** [https://gnucobol.sourceforge.io/](https://gnucobol.sourceforge.io/)

## Comparativa de Lenguajes

| Lenguaje   | Año  | Paradigma              | Tipado    | Uso Principal                     |
|------------|------|------------------------|-----------|-----------------------------------|
| **Haskell**| 1990 | Funcional puro         | Estático  | Académico, finanzas               |
| **Elixir** | 2011 | Funcional, concurrente | Dinámico  | Web en tiempo real, telecom       |
| **Crystal**| 2014 | Orientado a objetos    | Estático  | Apps web de alto rendimiento      |
| **Nim**    | 2008 | Multi-paradigma        | Estático  | Sistemas, scripting, juegos       |
| **COBOL**  | 1959 | Imperativo, procedural | Estático  | Banca, sistemas legacy            |

## Notas

- Cada archivo incluye comentarios con las instrucciones de compilación/ejecución.
- Tener instalado el compilador/intérprete correspondiente.
- Crystal no está disponible nativamente en Windows (usar WSL).
