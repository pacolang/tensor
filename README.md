<p align="center">
  <a href="https://github.com/pacolang/tensor"><img alt="License" src="https://img.shields.io/github/license/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/issues"><img alt="Issues" src="https://img.shields.io/github/issues/pacolang/tensor"></a>
</p>

<h1 align="center">Tensor</h1>

<p align="center">
  A dense, row-major tensor type with compile-time shapes and autodiff, for <a href="https://github.com/pacolang/paco">Paco</a>.
  <br />
  <a href="docs/spec.md"><strong>Explore the spec »</strong></a>
  <br />
  <br />
  <a href="https://github.com/pacolang/paco">View the Compiler</a>
  ·
  <a href="https://github.com/pacolang/tensor/issues/new">Report a Bug</a>
  ·
  <a href="https://github.com/pacolang/rfcs">Propose an RFC</a>
</p>

**Read this in:** **English** · [Português](README.pt-BR.md) · [Español](README.es.md)

> **Status:** one importable module, `tensor` (dense N-dimensional arrays with compile-time shapes). `Matrix`/`DataFrame` build on this and live at [`pacolang/math`](https://github.com/pacolang/math); a BLAS accelerator for `matmul` is planned at [`pacolang/blas`](https://github.com/pacolang/blas) — see [Ecosystem](#ecosystem).

## Table of Contents

- [About](#about)
- [Ecosystem](#ecosystem)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## About

`tensor::Tensor<T: Numeric, const D: int...>` is a dense, row-major tensor
whose rank and dimensions are part of its type — each dimension is either
a static extent or `Dyn`, resolved at run time — with elementwise
arithmetic (panicking and `checked_*` forms), `matmul`, `concat` along a
leading `Dyn` axis, and a `stdlib::autodiff::Differentiable` implementation
with hand-written derivatives for `add`/`sub`/`mul`/`scale`/`sum`/`matmul`.
See [`docs/spec.md`](docs/spec.md) for the full API.

Per [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md),
`Tensor` satisfies none of the four criteria for staying in `paco`'s
`stdlib` — no compiler feature needs `Tensor` specifically, only types that
satisfy `Differentiable` and const-generic shape checking, which any type
can — so it lives here instead, as its own official library.

## Ecosystem

One organization, `github.com/pacolang`, one repository per project.
[`pacolang/paco`](https://github.com/pacolang/paco) is the core: compiler,
runtime and `stdlib`, one version. `pacolang/tensor` is an official library
next to it, versioned independently, fetched with
`paco get github.com/pacolang/tensor@<version>` the way any dependency is.
[`pacolang/math`](https://github.com/pacolang/math) (`Matrix`, `DataFrame`)
depends on this library. Design decisions for the language and its
ecosystem are recorded as RFCs in [`pacolang/rfcs`](https://github.com/pacolang/rfcs),
never as ADRs.

## Getting Started

### Prerequisites

- A `paco` toolchain — see [`pacolang/paco`](https://github.com/pacolang/paco)
  for building or installing one.
- A `paco.mod` in your project (`paco mod init` if you don't have one yet).

### Installation

```bash
paco get github.com/pacolang/tensor@<version>
paco mod tidy
```

## Usage

```paco
use github.com/pacolang/tensor;

fn main() {
    // A static-shape tensor: 2x3, both dimensions known at compile time.
    let a = tensor::Tensor<f32, 2, 3>::zeros();
    let b = tensor::Tensor<f32, 2, 3>::zeros();
    let c = a.add(&b); // panics on a shape mismatch; use checked_add otherwise

    // Matrix multiply: the inner dimension is proved equal by the type.
    let m = tensor::Tensor<f32, 2, 3>::zeros();
    let n = tensor::Tensor<f32, 3, 4>::zeros();
    let product = m.matmul(&n); // Tensor<f32, 2, 4>
}
```

See [`docs/spec.md`](docs/spec.md) for `Dyn` dimensions, `checked_*`
operators, and `Differentiable`/`grad`.

## Roadmap

- `grad` over `Tensor` cannot yet be exercised end to end — a compiler gap
  in method calls on a `grad`-returned gradient for a multi-registration
  generic type used from outside its declaring module. Tracked in
  [`docs/spec.md`](docs/spec.md), under `stdlib::autodiff::Differentiable`; not this library's own bug.

See this repository's [issues](https://github.com/pacolang/tensor/issues)
and [milestones](https://github.com/pacolang/tensor/milestones) for
day-to-day tracking.

## Contributing

Contributions are what make the open-source community such an amazing
place to learn and create. Any contribution you make is **greatly
appreciated**.

1. Fork the repository.
2. Create your feature branch (`git checkout -b feat/my-feature`).
3. Run `paco test` before opening a pull request.
4. Commit your changes and open a pull request.

For a language or ecosystem design change, open an RFC in
[`pacolang/rfcs`](https://github.com/pacolang/rfcs) first.

## License

Distributed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE)
for more information.

## Contact

Project Link: [https://github.com/pacolang/tensor](https://github.com/pacolang/tensor)
