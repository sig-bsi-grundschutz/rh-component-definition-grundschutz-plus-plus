# compliance-trestle-template-component-definition

compliance-trestle repository for agile authoring of component-definition

Prerequisite: [component-definition template](https://github.com/IBM/compliance-trestle-template-component-definition) has been used to create repo for [agile authoring](https://github.com/IBM/compliance-trestle-agile-authoring).

##### Schema lint

[`.github/workflows/oscal-schema-lint.yml`](.github/workflows/oscal-schema-lint.yml) runs on PRs/pushes that touch `component-definitions/**/*.json` (and on manual dispatch). It validates each `component-definition.json` with:

1. **NIST OSCAL** via [`oscal-cli`](https://github.com/metaschema-framework/oscal-cli) (same approach as [BSI-Bund/Stand-der-Technik-Bibliothek#120](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/pull/120) and the catalog tip repo)
2. **BSI overlay** via [`check-jsonschema`](https://github.com/python-jsonschema/check-jsonschema) against [`bsi_oscal_overlay_schema.json`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/documentation/schemas/bsi_oscal_overlay_schema.json) from upstream `main`

______________________________________________________________________

We are a Cloud Native Computing Foundation sandbox project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://www.cncf.io/wp-content/uploads/2022/07/cncf-white-logo.svg">
  <img src="https://www.cncf.io/wp-content/uploads/2022/07/cncf-color-bg.svg" width=300 />
</picture>

The Linux Foundation® (TLF) has registered trademarks and uses trademarks. For a list of TLF trademarks, see [Trademark Usage](https://www.linuxfoundation.org/legal/trademark-usage).

*OSCAL Compass is an independent open source project. It is not affiliated with, endorsed by, or sponsored by the National Institute of Standards and Technology (NIST) or any other government agency.*

*OSCAL Compass was originally contributed by IBM.*
