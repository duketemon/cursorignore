# .cursorignore Templates

Ready-to-use `.cursorignore` templates for 20 popular languages and frameworks. Each template is self-contained with credential protection, ecosystem-specific secrets, dependency exclusions, and build artifact filters.

`.cursorignore` controls which files Cursor's AI can access. It uses `.gitignore` syntax. Files listed are excluded from tab completions, chat context, codebase indexing, and `@`-mentions. `.gitignore` protects your repo — `.cursorignore` protects your context window and your secrets.

Docs: [docs.cursor.com/context/ignore-files](https://docs.cursor.com/context/ignore-files)

## How to Use

```bash
# Copy a template into your project and rename it
cp nextjs.cursorignore /path/to/your/project/.cursorignore

# Or combine the generic baseline with a stack template for maximum coverage
cat generic.cursorignore nextjs.cursorignore > /path/to/your/project/.cursorignore
```

After copying, add any project-specific directories (legacy modules, out-of-scope services) and reindex: `Cmd+Shift+P` → **Cursor: Reindex**.

## Templates

| Template | Best for | Key exclusions |
|----------|----------|----------------|
| [`generic.cursorignore`](generic.cursorignore) | Any project (universal baseline) | Secrets, keys, certs, cloud creds, build outputs, logs, binaries, OS artifacts |
| [`typescript.cursorignore`](typescript.cursorignore) | TypeScript | `node_modules/`, `*.tsbuildinfo`, `.turbo/` |
| [`javascript.cursorignore`](javascript.cursorignore) | JavaScript / Node.js | `node_modules/`, `bower_components/`, minified files |
| [`python.cursorignore`](python.cursorignore) | Python | `.venv/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/` |
| [`java.cursorignore`](java.cursorignore) | Java | `target/`, `build/`, `.gradle/`, `*.class` |
| [`csharp.cursorignore`](csharp.cursorignore) | C# / .NET | `bin/`, `obj/`, `.vs/`, `packages/` |
| [`go.cursorignore`](go.cursorignore) | Go | `vendor/`, `*.pb.go`, `*_grpc.pb.go` |
| [`rust.cursorignore`](rust.cursorignore) | Rust | `target/` |
| [`php.cursorignore`](php.cursorignore) | PHP | `vendor/`, `.phpunit.cache/` |
| [`swift.cursorignore`](swift.cursorignore) | Swift / iOS / Xcode | `DerivedData/`, `Pods/`, `xcuserdata/`, `.build/` |
| [`kotlin.cursorignore`](kotlin.cursorignore) | Kotlin / Android | `build/`, `.gradle/`, `.kotlin/` |
| [`react.cursorignore`](react.cursorignore) | React | `node_modules/`, `storybook-static/`, `build/` |
| [`nextjs.cursorignore`](nextjs.cursorignore) | Next.js | `.next/`, `out/`, `.vercel/`, `.turbo/` |
| [`vue.cursorignore`](vue.cursorignore) | Vue.js / Nuxt | `.nuxt/`, `.output/`, `.nitro/` |
| [`angular.cursorignore`](angular.cursorignore) | Angular | `.angular/`, `e2e/` artifacts |
| [`django.cursorignore`](django.cursorignore) | Django | `staticfiles/`, `media/`, `db.sqlite3`, `**/local_settings.py` |
| [`fastapi.cursorignore`](fastapi.cursorignore) | FastAPI | `**/openapi_client/`, `uploads/` |
| [`springboot.cursorignore`](springboot.cursorignore) | Spring Boot | `**/generated-sources/`, `.spring/`, `**/application-secret.*` |
| [`laravel.cursorignore`](laravel.cursorignore) | Laravel | `storage/framework/`, `bootstrap/cache/`, `auth.json` |
| [`rails.cursorignore`](rails.cursorignore) | Ruby on Rails | `vendor/bundle/`, `**/config/master.key`, `**/config/credentials.yml.enc` |
| [`flutter.cursorignore`](flutter.cursorignore) | Flutter / Dart | `.dart_tool/`, platform build dirs, `*.g.dart`, `**/key.properties` |

## Why These Exclusions

### Secrets and credentials

Prevent API keys, tokens, certificates, and service account files from being sent to LLM providers. Every template includes `.env`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `*.keystore`. The generic baseline adds SSH keys, cloud provider creds (`.aws/`, Firebase, GCP service accounts), Terraform state, `.htpasswd`, and GPG files. Stack templates add ecosystem-specific secrets: `.npmrc` for Node, `.pypirc` for Python, `auth.json` for PHP, `config/master.key` for Rails, `**/application-secret.*` for Spring Boot, `**/local_settings.py` for Django, `**/key.properties` and `**/google-services.json` for Flutter/Kotlin/Swift.

### Dependencies and vendored code

`node_modules/`, `vendor/`, `.venv/`, `Pods/`, `packages/`, `bower_components/` — dependency trees contain 10,000-100,000+ files that are not your code. Including them drowns out project source and wastes tokens.

### Build outputs and caches

`dist/`, `build/`, `target/`, `bin/`, `.next/`, `.nuxt/`, `.angular/`, `DerivedData/`, `.gradle/`, `.turbo/`, `.eslintcache`, `.pytest_cache/` — derived artifacts add bulk without providing information the source files don't already contain.

### Generated code

`**/generated/`, `**/generated-sources/`, `*.pb.go`, `*.g.dart`, `*.freezed.dart`, `**/openapi_client/` — machine-produced from source-of-truth definitions. The AI should reason from the source, not the output.

### Logs, reports, and temp files

`*.log`, `coverage/`, `TestResults/`, `tmp/`, `*.swp` — high-churn runtime output with no implementation value.

### Binary assets

`*.zip`, `*.pdf`, `*.exe`, `*.dll`, `*.sqlite` — LLMs cannot parse binary content. Including them wastes context on data that produces zero useful reasoning.

### Framework-specific heavy directories

`staticfiles/` (Django), `storage/framework/` (Laravel), `public/assets/` (Rails), platform build dirs (Flutter), `xcuserdata/` (Xcode), `.vercel/` (Next.js), `storybook-static/` (React) — compiled output, uploads, or ephemeral runtime state irrelevant to application logic.

## Contributing

Contributions are accepted through pull requests only.

When submitting a new template:

1. Name the file `{stack}.cursorignore`
2. Include a self-contained secrets section (`.env`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `*.keystore` at minimum)
3. Add ecosystem-specific credential files where applicable
4. Follow the `# ---` section comment structure used in existing templates
5. Explain **why** a pattern is excluded, not just what it matches
6. Keep optional/high-risk exclusions commented out so users opt in explicitly
