# Open State Machine

Meta repository for the [Open State Machine](https://openstatemachine.org) project. It pins the Statum engine, Statum Console, and marketing site as git submodules so you can work on the full stack from one checkout.

| Submodule | Repository | Description |
|-----------|------------|-------------|
| [`engine/`](engine/) | [openstatemachine/engine](https://github.com/openstatemachine/engine) | Statum runtime and OSML language module (Java / Spring Boot) |
| [`console/`](console/) | [openstatemachine/console](https://github.com/openstatemachine/console) | Web UI and shared graph kit (React / Vite) |
| [`osml-validator/`](osml-validator/) | [openstatemachine/osml-validator](https://github.com/openstatemachine/osml-validator) | OSML JSON Schema + semantic validation (TypeScript, engine parity) |
| [`website/`](website/) | [openstatemachine/website](https://github.com/openstatemachine/website) | Private Astro site for openstatemachine.org |

## Clone

```bash
git clone --recurse-submodules git@github.com:openstatemachine/openstatemachine.git
cd openstatemachine
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

The `website` submodule is **private** — you need access to the `openstatemachine` GitHub org to clone it.

## Update submodules

Pull the latest commits recorded by this meta repo:

```bash
git submodule update --init --recursive
```

Move submodules to each repo's default branch tip:

```bash
git submodule update --remote --merge
```

## Local development

Terminal 1 — engine:

```bash
cd engine
mvn -pl engine spring-boot:run
```

API at `http://localhost:8080/api/`.

Terminal 2 — console:

```bash
cd console/frontend
npm install
npm run dev
```

Console at `http://localhost:5173` (proxies `/api` to the engine).

Terminal 3 — website (optional):

```bash
cd website
npm install
npm run dev
```

Site at `http://localhost:4321`.

See each submodule's README for Docker, tests, and deployment:

- [engine/README.md](engine/README.md)
- [console/README.md](console/README.md)
- [website/README.md](website/README.md)

## License

Apache License 2.0. See submodule repositories for full license text.
