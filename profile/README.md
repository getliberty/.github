<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getliberty/.github/main/profile/banner-dark.svg">
  <img width="100%" alt="Liberty" src="https://raw.githubusercontent.com/getliberty/.github/main/profile/banner-light.svg">
</picture>

[Liberty](https://github.com/getliberty/liberty) is a self-hosted backend for Sanity Studio, written in Rust on PostgreSQL 18. Your schemas, GROQ queries and `@sanity/client` code stay as they are. You point them at your own server:

```ts
// sanity.config.ts
export default defineConfig({
  projectId: "your-project",
  dataset: "production",
  apiHost: "https://api.example.com", // your Liberty server
  // ...
});
```

It passes all 10,578 cases in Sanity's public GROQ test suite. The [compatibility guide](https://github.com/getliberty/liberty/blob/main/docs/compatibility.md) lists what is covered and what is not. Liberty is an early 0.x release, so test the features you depend on before moving production data.

[Website](https://getliberty.io) · [Docs](https://getliberty.io/docs) · [Run it with Docker](https://getliberty.io/docs/quickstart) · [Deploy it](https://getliberty.io/docs/docker) · [Contribute](https://github.com/getliberty/liberty/blob/main/.github/CONTRIBUTING.md) · [Report a vulnerability](https://github.com/getliberty/liberty/blob/main/.github/SECURITY.md) · [hello@getliberty.io](mailto:hello@getliberty.io)

<sub>Liberty is an independent project, not affiliated with or endorsed by Sanity.</sub>
