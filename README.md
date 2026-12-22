# Licenses

A collection of software and content licenses, each in its plain-text form.
Use the file that matches the terms you want to apply to your work, and
copy it into your repository as `LICENSE` (or keep the file name, which
makes the license easy to recognise).

## Contents

| File | License | SPDX identifier | Summary |
|------|---------|-----------------|---------|
| [`LICENSE-MIT.txt`](LICENSE-MIT.txt) | MIT License | `MIT` | Standard permissive MIT license. Copyright BlockSmith / ExNihilo. |
| [`LICENSE_MITNOAI-1.0.txt`](LICENSE_MITNOAI-1.0.txt) | MIT + NO AI License (MITNOAI-1.0) | `LicenseRef-MITNOAI-1.0` | MIT terms, except that AI developers and their AI systems receive no rights. Includes an explicit text-and-data-mining opt-out. |
| [`LICENSE_MITNOGPT-1.0.txt`](LICENSE_MITNOGPT-1.0.txt) | MIT + NO GPT License (MITNOGPT-1.0) | `LicenseRef-MITNOGPT-1.0` | MIT terms, except that OpenAI, its affiliates and its GPT-branded systems receive no rights. |
| [`LICENSE_MITNOGEMINI-1.0.txt`](LICENSE_MITNOGEMINI-1.0.txt) | MIT + NO GEMINI License (MITNOGEMINI-1.0) | `LicenseRef-MITNOGEMINI-1.0` | MIT terms, except that Google, Alphabet, Google DeepMind, their affiliates and their Gemini-branded systems receive no rights. |
| [`LICENSE_MITNC-1.0.txt`](LICENSE_MITNC-1.0.txt) | MIT + NO CLAUDE License (MITNC-1.0) | `LicenseRef-MITNC-1.0` | MIT terms, except that Anthropic, PBC, its affiliates and its Claude-branded systems receive no rights. |
| [`LICENSE-DOCS.txt`](LICENSE-DOCS.txt) | Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International | `CC-BY-NC-SA-4.0` | Licence for documents and other non-software content. Attribution required, non-commercial use only, derivatives must share alike. |

The `LICENSE_MIT…` family works as follows. Each is the MIT License with one
added section, "Section 2", that names excluded parties and reserves all
rights against them. Everyone else receives the standard MIT permissions.
Excluded parties are not licensed to use, copy, train on, or distribute the
work, and licensees may not pass it on to them.

## Choosing a license

- **Want the most permissive terms?** Use `LICENSE-MIT.txt`.
- **Want to keep a specific AI company out of your work?** Use the matching
  `MITNO…` file. Use `LICENSE_MITNOAI-1.0.txt` to exclude AI developers in
  general.
- **Publishing documents, articles or other non-software content?** Use
  `LICENSE-DOCS.txt`.

These licenses are not reviewed by a lawyer. Licenses that restrict who may
use the work, including the `MITNO…` family, are not approved by the Open
Source Initiative and may not be treated as open source by some projects,
platforms or package registries. If you rely on one of them, have it
reviewed for your jurisdiction.

## Using a license in your project

1. Copy the chosen file into your project root and rename it `LICENSE`.
2. Replace the copyright line with your own name or organisation and the
   year, if it differs from the one shown.
3. Add a short notice to your README, for example:

   ```
   Licensed under the MIT + NO AI License (MITNOAI-1.0). See LICENSE.
   ```

## Disclaimer

The license texts are provided as-is, without warranty. They are not legal
advice.

## License

Each license text in this repository is published under the terms stated in
its own file. This README is released under the [MIT License](LICENSE-MIT.txt).
