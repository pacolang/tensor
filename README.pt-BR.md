<p align="center">
  <a href="https://github.com/pacolang/tensor"><img alt="License" src="https://img.shields.io/github/license/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/pacolang/tensor"></a>
  <a href="https://github.com/pacolang/tensor/issues"><img alt="Issues" src="https://img.shields.io/github/issues/pacolang/tensor"></a>
</p>

<h1 align="center">Tensor</h1>

<p align="center">
  Um tipo de tensor denso, row-major, com formas verificadas em tempo de compilação e autodiff, para o <a href="https://github.com/pacolang/paco">Paco</a>.
  <br />
  <a href="docs/spec.md"><strong>Veja a especificação »</strong></a>
  <br />
  <br />
  <a href="https://github.com/pacolang/paco">Ver o Compilador</a>
  ·
  <a href="https://github.com/pacolang/tensor/issues/new">Reportar um Bug</a>
  ·
  <a href="https://github.com/pacolang/rfcs">Propor uma RFC</a>
</p>

**Leia em:** [English](README.md) · **Português** · [Español](README.es.md)

> **Status:** um módulo importável, `tensor` (arrays densos N-dimensionais com formas verificadas em tempo de compilação). `Matrix`/`DataFrame` são construídos sobre este e vivem em [`pacolang/math`](https://github.com/pacolang/math); um acelerador BLAS para `matmul` está planejado em [`pacolang/blas`](https://github.com/pacolang/blas) — veja [Ecossistema](#ecossistema).

## Sumário

- [Sobre](#sobre)
- [Ecossistema](#ecossistema)
- [Primeiros Passos](#primeiros-passos)
- [Uso](#uso)
- [Roteiro](#roteiro)
- [Contribuindo](#contribuindo)
- [Licença](#licença)
- [Contato](#contato)

## Sobre

`tensor::Tensor<T: Numeric, const D: int...>` é um tensor denso, row-major,
cujo rank e dimensões fazem parte do seu tipo — cada dimensão é uma
extensão estática ou `Dyn`, resolvida em tempo de execução — com
aritmética elemento a elemento (formas com panic e formas `checked_*`),
`matmul`, `concat` ao longo de um eixo `Dyn` líder, e uma implementação de
`stdlib::autodiff::Differentiable` com derivadas escritas à mão para
`add`/`sub`/`mul`/`scale`/`sum`/`matmul`. Veja [`docs/spec.md`](docs/spec.md)
para a API completa.

Pela [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md),
`Tensor` não satisfaz nenhum dos quatro critérios para permanecer no
`stdlib` do `paco` — nenhuma feature do compilador precisa especificamente
de `Tensor`, apenas de tipos que satisfazem `Differentiable` e verificação
de forma por generics const, o que qualquer tipo pode fazer — então ele
vive aqui, como sua própria biblioteca oficial.

## Ecossistema

Uma organização, `github.com/pacolang`, um repositório por projeto.
[`pacolang/paco`](https://github.com/pacolang/paco) é o núcleo: compilador,
runtime e `stdlib`, uma única versão. `pacolang/tensor` é uma biblioteca
oficial ao lado dele, versionada de forma independente, obtida com
`paco get github.com/pacolang/tensor@<versão>` da mesma forma que qualquer
dependência. [`pacolang/math`](https://github.com/pacolang/math)
(`Matrix`, `DataFrame`) depende desta biblioteca. Decisões de design da
linguagem e do seu ecossistema são registradas como RFCs em
[`pacolang/rfcs`](https://github.com/pacolang/rfcs), nunca como ADRs.

## Primeiros Passos

### Pré-requisitos

- Um toolchain `paco` — veja [`pacolang/paco`](https://github.com/pacolang/paco)
  para construir ou instalar um.
- Um `paco.mod` no seu projeto (`paco mod init` se ainda não tiver um).

### Instalação

```bash
paco get github.com/pacolang/tensor@<versão>
paco mod tidy
```

## Uso

```paco
use github.com/pacolang/tensor;

fn main() {
    // Um tensor de forma estática: 2x3, ambas as dimensões conhecidas em
    // tempo de compilação.
    let a = tensor::Tensor<f32, 2, 3>::zeros();
    let b = tensor::Tensor<f32, 2, 3>::zeros();
    let c = a.add(&b); // dá panic em caso de mismatch de forma; use checked_add caso contrário

    // Multiplicação de matrizes: a dimensão interna é provada igual pelo tipo.
    let m = tensor::Tensor<f32, 2, 3>::zeros();
    let n = tensor::Tensor<f32, 3, 4>::zeros();
    let product = m.matmul(&n); // Tensor<f32, 2, 4>
}
```

Veja [`docs/spec.md`](docs/spec.md) para dimensões `Dyn`, operadores
`checked_*`, e `Differentiable`/`grad`.

## Roteiro

- `grad` sobre `Tensor` ainda não pode ser exercitado de ponta a ponta —
  uma lacuna do compilador em chamadas de método sobre um gradiente
  retornado por `grad`, para um tipo genérico com múltiplos registros de
  derivada usado fora do módulo que o declara. Registrado em
  [`docs/spec.md`](docs/spec.md), na seção `stdlib::autodiff::Differentiable`; não é um bug desta biblioteca.

Veja as [issues](https://github.com/pacolang/tensor/issues) e os
[milestones](https://github.com/pacolang/tensor/milestones) deste
repositório para o acompanhamento do dia a dia.

## Contribuindo

Contribuições são o que fazem da comunidade open-source um lugar incrível
para aprender e criar. Qualquer contribuição sua é **muito bem-vinda**.

1. Faça um fork do repositório.
2. Crie sua branch de feature (`git checkout -b feat/minha-feature`).
3. Rode `paco test` antes de abrir um pull request.
4. Faça commit das suas mudanças e abra um pull request.

Para uma mudança de design de linguagem ou de ecossistema, abra uma RFC em
[`pacolang/rfcs`](https://github.com/pacolang/rfcs) primeiro.

## Licença

Distribuído sob a Apache License, Version 2.0. Veja [`LICENSE`](LICENSE)
para mais informações.

## Contato

Link do projeto: [https://github.com/pacolang/tensor](https://github.com/pacolang/tensor)
