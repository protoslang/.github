<p align="center">
  <a href="https://www.protoslang.com/">
    <img src="https://raw.githubusercontent.com/protoslang/protos/main/docs/assets/branding/protos-logo.png" alt="Protos" width="360">
  </a>
</p>

<h3 align="center">Objects. Messages. Delegation. No classes.</h3>

<p align="center">
  An experimental, prototype-based programming language built from first principles<br>
  and powered by GraalVM and Truffle.
</p>

<p align="center">
  <a href="https://github.com/protoslang/protos/releases"><img src="https://img.shields.io/github/v/release/protoslang/protos?include_prereleases&amp;label=prerelease&amp;style=flat-square&amp;color=087ea4" alt="Latest prerelease"></a>
  <a href="https://github.com/protoslang/protos/actions/workflows/tests.yml?query=branch%3Amain"><img src="https://github.com/protoslang/protos/actions/workflows/tests.yml/badge.svg?branch=main" alt="CI on main"></a>
  <a href="https://github.com/protoslang/protos/blob/main/LICENSE.TXT"><img src="https://img.shields.io/badge/license-APL--1.0-blue?style=flat-square" alt="APL-1.0 license"></a>
  <a href="https://github.com/protoslang/protos"><img src="https://img.shields.io/github/stars/protoslang/protos?style=flat-square&amp;logo=github" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://www.protoslang.com/"><strong>Website</strong></a> ·
  <a href="https://github.com/protoslang/protos/blob/main/docs/guide/README.md"><strong>Documentation</strong></a> ·
  <a href="https://github.com/protoslang/protos/blob/main/docs/guide/00-try-protos.md"><strong>Get started</strong></a> ·
  <a href="https://github.com/protoslang/protos/discussions"><strong>Discussions</strong></a>
</p>

---

## ✨ A small language model with room to grow

Protos builds object-oriented programming around a single object-and-slot model. Objects delegate directly to other objects instead of belonging to classes. Closures, execution contexts, Futures and Actors compose with this same model.

| Language | Runtime and ecosystem |
| :--- | :--- |
| Prototype-based objects and explicit delegation | GraalVM / Truffle optimizing runtime |
| Slots for object state and lexical bindings | Standalone Native Image and portable JVM distributions |
| Closures as the single executable value | Standard Library and developer tooling |
| Structured concurrency, Futures and Actors | VS Code integration and development containers |

**Development status:** Core v0.1 draft specification; reference implementation under active development. Published releases are experimental prereleases.

## 💡 A first look

```js
animal: {
    alive: true

    speak: () => {
        print(name)
    }
}

dog: animal {
    name: "Rex"
}

dog.speak() // Rex
```

No class or constructor declaration: `dog` delegates directly to `animal`, and the inherited closure executes with `dog` as its receiver.

`:` creates a slot. `=` modifies an existing slot. Reads may delegate; writes never silently modify an ancestor.

[Explore the programming guide →](https://github.com/protoslang/protos/blob/main/docs/guide/README.md)

## 🚀 Try Protos

On supported Linux x86_64 systems with dynamic glibc 2.39 or newer, the official installer selects a compatible Native prerelease. No separate Java, GraalVM or Maven installation is needed to run it.

```sh
curl -fsSL https://raw.githubusercontent.com/protoslang/protos/main/dist/install.sh | sh
"$HOME/.local/bin/protos" -e 'print("Hello, Protos!")'
```

[Installation guide](https://github.com/protoslang/protos/blob/main/docs/guide/00-try-protos.md) · [Published releases](https://github.com/protoslang/protos/releases) · [Examples](https://github.com/protoslang/protos/tree/main/protos/examples) · [Executable tutorials](https://github.com/protoslang/protos/tree/main/protos/tutorials)

## 🧩 Explore the ecosystem

| Repository | What you will find |
| :--- | :--- |
| [**protos**](https://github.com/protoslang/protos) | Language specification, reference runtime, Standard Library and development tools. |
| [**protos-benchmarks**](https://github.com/protoslang/protos-benchmarks) | Reproducible cross-language benchmarks and performance analysis. |
| [**protos-vscode-extension**](https://github.com/protoslang/protos-vscode-extension) | Official Visual Studio Code integration. |
| [**protos-devcontainer**](https://github.com/protoslang/protos-devcontainer) | Ready-to-use environment for developing with Protos. |
| [**protos-website**](https://github.com/protoslang/protos-website) | Source of the official website, implemented in Protos itself. |
| [**protos-tools**](https://github.com/protoslang/protos-tools) | Independent applications built with the public Protos language and Standard Library. |
| [**protos-realworld-example-app**](https://github.com/protoslang/protos-realworld-example-app) | Experimental RealWorld backend with HTTP, Actors, authentication and SQLite persistence. |
| [**protos-project-docs**](https://github.com/protoslang/protos-project-docs) | Architecture decisions, project records and implementation evidence. |

## 🛠️ Built with Protos

- **[protoslang.com](https://www.protoslang.com/)** — the official website is served by a Protos Native application.
- **[ProtosEdit](https://github.com/protoslang/protos-tools)** — an experimental multi-document terminal editor.
- **[RealWorld / Conduit](https://github.com/protoslang/protos-realworld-example-app)** — a nontrivial backend showcasing networking, concurrency and persistent application state.

## 🌱 Help shape the language

Protos is open source under the [Adaptive Public License 1.0](https://github.com/protoslang/protos/blob/main/LICENSE.TXT). Questions, feedback, experiments and contributions are welcome. AI-assisted contributions are welcome, too; all contributions are evaluated on correctness, design coherence and validation.

[Roadmap](https://github.com/protoslang/protos/blob/main/ROADMAP.md) · [Development project](https://github.com/orgs/protoslang/projects/1) · [Contributing](https://github.com/protoslang/protos/blob/main/CONTRIBUTING.md) · [Report an issue](https://github.com/protoslang/protos/issues)

<p align="center">
  <a href="https://www.reddit.com/r/Protos/"><img src="https://img.shields.io/badge/Reddit-r%2FProtos-FF4500?style=for-the-badge&amp;logo=reddit&amp;logoColor=white" alt="Reddit community"></a>
  <a href="https://x.com/ProtosLang"><img src="https://img.shields.io/badge/X-ProtosLang-000000?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="Follow Protos on X"></a>
  <a href="https://github.com/protoslang/protos/discussions"><img src="https://img.shields.io/badge/GitHub-Discussions-24292f?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub Discussions"></a>
</p>
