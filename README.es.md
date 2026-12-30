<p align="center">
  <a href="https://github.com/pacolang/tensor"><img alt="License" src="https://img.shields.io/github/license/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/issues"><img alt="Issues" src="https://img.shields.io/github/issues/pacolang/tensor"></a>
</p>

<h1 align="center">Tensor</h1>

<p align="center">
  Un tipo de tensor denso, row-major, con formas verificadas en tiempo de compilación y autodiff, para <a href="https://github.com/pacolang/paco">Paco</a>.
  <br />
  <a href="docs/spec.md"><strong>Ver la especificación »</strong></a>
  <br />
  <br />
  <a href="https://github.com/pacolang/paco">Ver el Compilador</a>
  ·
  <a href="https://github.com/pacolang/tensor/issues/new">Reportar un Error</a>
  ·
  <a href="https://github.com/pacolang/rfcs">Proponer una RFC</a>
</p>

**Leer en:** [English](README.md) · [Português](README.pt-BR.md) · **Español**

> **Estado:** un módulo importable, `tensor` (arreglos densos N-dimensionales con formas verificadas en tiempo de compilación). `Matrix`/`DataFrame` se construyen sobre este y viven en [`pacolang/math`](https://github.com/pacolang/math); un acelerador BLAS para `matmul` está planeado en [`pacolang/blas`](https://github.com/pacolang/blas) — ver [Ecosistema](#ecosistema).

## Índice

- [Acerca de](#acerca-de)
- [Ecosistema](#ecosistema)
- [Primeros Pasos](#primeros-pasos)
- [Uso](#uso)
- [Hoja de Ruta](#hoja-de-ruta)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
- [Contacto](#contacto)

## Acerca de

`tensor::Tensor<T: Numeric, const D: int...>` es un tensor denso,
row-major, cuyo rank y dimensiones forman parte de su tipo — cada
dimensión es una extensión estática o `Dyn`, resuelta en tiempo de
ejecución — con aritmética elemento a elemento (formas con panic y formas
`checked_*`), `matmul`, `concat` a lo largo de un eje `Dyn` principal, y
una implementación de `stdlib::autodiff::Differentiable` con derivadas
escritas a mano para `add`/`sub`/`mul`/`scale`/`sum`/`matmul`. Ver
[`docs/spec.md`](docs/spec.md) para la API completa.

Según la [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md),
`Tensor` no satisface ninguno de los cuatro criterios para permanecer en
el `stdlib` de `paco` — ninguna función del compilador necesita `Tensor`
específicamente, solo tipos que satisfagan `Differentiable` y
verificación de forma por generics const, lo que cualquier tipo puede
hacer — así que vive aquí, como su propia biblioteca oficial.

## Ecosistema

Una organización, `github.com/pacolang`, un repositorio por proyecto.
[`pacolang/paco`](https://github.com/pacolang/paco) es el núcleo:
compilador, runtime y `stdlib`, una sola versión. `pacolang/tensor` es una
biblioteca oficial junto a él, versionada de forma independiente,
obtenida con `paco get github.com/pacolang/tensor@<versión>` de la misma
forma que cualquier dependencia. [`pacolang/math`](https://github.com/pacolang/math)
(`Matrix`, `DataFrame`) depende de esta biblioteca. Las decisiones de
diseño del lenguaje y de su ecosistema se registran como RFCs en
[`pacolang/rfcs`](https://github.com/pacolang/rfcs), nunca como ADRs.

## Primeros Pasos

### Requisitos previos

- Un toolchain de `paco` — ver [`pacolang/paco`](https://github.com/pacolang/paco)
  para compilar o instalar uno.
- Un `paco.mod` en tu proyecto (`paco mod init` si todavía no tienes uno).

### Instalación

```bash
paco get github.com/pacolang/tensor@<versión>
paco mod tidy
```

## Uso

```paco
use github.com/pacolang/tensor;

fn main() {
    // Un tensor de forma estática: 2x3, ambas dimensiones conocidas en
    // tiempo de compilación.
    let a = tensor::Tensor<f32, 2, 3>::zeros();
    let b = tensor::Tensor<f32, 2, 3>::zeros();
    let c = a.add(&b); // falla (panic) si las formas no coinciden; usa checked_add si no

    // Multiplicación de matrices: la dimensión interna es probada igual por el tipo.
    let m = tensor::Tensor<f32, 2, 3>::zeros();
    let n = tensor::Tensor<f32, 3, 4>::zeros();
    let product = m.matmul(&n); // Tensor<f32, 2, 4>
}
```

Ver [`docs/spec.md`](docs/spec.md) para dimensiones `Dyn`, operadores
`checked_*`, y `Differentiable`/`grad`.

## Hoja de Ruta

- `grad` sobre `Tensor` todavía no se puede ejercitar de extremo a extremo —
  una brecha del compilador en las llamadas a métodos sobre un gradiente
  devuelto por `grad`, para un tipo genérico con múltiples registros de
  derivada usado fuera del módulo que lo declara. Registrado en
  [`docs/spec.md`](docs/spec.md), en la sección `stdlib::autodiff::Differentiable`; no es un error de esta biblioteca.

Ver los [issues](https://github.com/pacolang/tensor/issues) y los
[milestones](https://github.com/pacolang/tensor/milestones) de este
repositorio para el seguimiento del día a día.

## Contribuir

Las contribuciones son lo que hace de la comunidad open-source un lugar
increíble para aprender y crear. Cualquier contribución tuya es **muy
bienvenida**.

1. Haz un fork del repositorio.
2. Crea tu rama de feature (`git checkout -b feat/mi-feature`).
3. Ejecuta `paco test` antes de abrir un pull request.
4. Haz commit de tus cambios y abre un pull request.

Para un cambio de diseño del lenguaje o del ecosistema, abre una RFC en
[`pacolang/rfcs`](https://github.com/pacolang/rfcs) primero.

## Licencia

Distribuido bajo la Apache License, Version 2.0. Ver [`LICENSE`](LICENSE)
para más información.

## Contacto

Enlace del proyecto: [https://github.com/pacolang/tensor](https://github.com/pacolang/tensor)
