# Third-Party Notices

SolidCAM GPPL IDE includes the following third-party software components.
The individual license texts are provided at the end of this document.

---

## Client (TypeScript, bundled into `extension.js`)

### vscode-languageclient (MIT)

- **Copyright** © Microsoft Corporation
- **License:** MIT
- **Home:** <https://github.com/microsoft/vscode-languageserver-node>
- **Version used:** 9.0.1

### Language protocol libraries (MIT)

- **Copyright** (c) Microsoft Corporation. All rights reserved.
- **License:** MIT
- **Home:** <https://github.com/microsoft/vscode-languageserver-node>
- **Packages:** `vscode-languageserver-protocol` 3.17.5, `vscode-languageserver-types` 3.17.5, `vscode-jsonrpc` 8.2.0
- **Note:** Bundled transitive dependencies of `vscode-languageclient`.

### brace-expansion and balanced-match (MIT)

- **Copyright** (c) 2013 Julian Gruber <julian@juliangruber.com>
- **License:** MIT
- **Home:** <https://github.com/juliangruber/brace-expansion>, <https://github.com/juliangruber/balanced-match>
- **Packages:** `brace-expansion` 2.1.7, `balanced-match` 1.0.2
- **Note:** Bundled through `vscode-languageclient` and `minimatch`.

### minimatch and semver (ISC)

- **Copyright (minimatch):** (c) 2011-2023 Isaac Z. Schlueter and Contributors
- **Copyright (semver):** (c) Isaac Z. Schlueter and Contributors
- **License:** ISC
- **Home:** <https://github.com/isaacs/minimatch>, <https://github.com/npm/node-semver>
- **Packages:** `minimatch` 5.1.9, `semver` 7.7.4
- **Note:** Bundled transitive dependencies of `vscode-languageclient`.

---

## Language Server (bundled into `server/SolidCAM.GPPL.Server.exe`)

### ANTLR 4 Runtime (BSD-3-Clause)

- **Copyright** (c) 2012-2020 The ANTLR Project. All rights reserved.
- **License:** BSD-3-Clause
- **Home:** <https://github.com/antlr/antlr4>
- **Package:** `Antlr4.Runtime.Standard` 4.13.1
- **Integration:** The generated parser is supplied by the private `SolidCAM.GPPL.Language` 1.2.1 package; the ANTLR runtime license remains unchanged.
- **Authors:** Eric Vergnaud, Terence Parr, Sam Harwell

### OmniSharp LanguageServer Protocol (MIT)

- **Copyright** OmniSharp and contributors © 2018
- **Source license copyright:** (c) .NET Foundation and Contributors. All Rights Reserved.
- **License:** MIT
- **Home:** <https://github.com/OmniSharp/csharp-language-server-protocol>
- **Author:** David Driscoll
- **Packages used (v0.19.9):**
  - `OmniSharp.Extensions.LanguageServer`
  - `OmniSharp.Extensions.LanguageServer.Shared`
  - `OmniSharp.Extensions.LanguageProtocol`
  - `OmniSharp.Extensions.JsonRpc.Generators`
- **Modified component:** `OmniSharp.Extensions.JsonRpc` 0.19.10-gppl.1,
  locally built from upstream 0.19.9, commit
  `445179ac1e5774c5e10433cb7066129b7d0cde29`.
- **Modification:** Request completion is delivered to late subscribers and
  synchronized with disposal to prevent completed JSON-RPC requests from being
  retained. This is a GPPL IDE patch, not an upstream OmniSharp release.

### Serilog (Apache-2.0)

- **Copyright** © Serilog Contributors
- **License:** Apache License 2.0
- **Home:** <https://serilog.net/>
- **Packages used:**
  - `Serilog` 3.1.1
  - `Serilog.Extensions.Logging` 8.0.0 (Copyright © Microsoft, Serilog Contributors)
  - `Serilog.Sinks.File` 5.0.0

### Microsoft .NET Runtime & Extensions (MIT)

- **Copyright** (c) .NET Foundation and Contributors. All rights reserved.
- **License:** MIT
- **Home:** <https://dotnet.microsoft.com/>
- **Components used:**
  - .NET 8.0 Runtime (self-contained publish — runtime is bundled into the `.exe`)
  - `Microsoft.Extensions.DependencyInjection` 8.0.0
  - `Microsoft.Extensions.Logging` 8.0.0
  - `Microsoft.Extensions.Logging.Abstractions` 8.0.0
  - `Microsoft.Extensions.Logging.Console` 8.0.0
  - `System.Text.Encoding.CodePages` 8.0.0
  - System.\* libraries (indirect dependencies of the above)

### MediatR (Apache-2.0)

- **Copyright** Jimmy Bogard
- **License:** Apache License 2.0
- **Home:** <https://github.com/jbogard/MediatR>
- **Package:** `MediatR` 8.1.0
- **Note:** Indirect dependency via OmniSharp.

### Newtonsoft.Json (MIT)

- **Copyright** © James Newton-King 2008
- **License:** MIT
- **Home:** <https://www.newtonsoft.com/json>
- **Package:** `Newtonsoft.Json` 13.0.3
- **Note:** Indirect dependency via OmniSharp.

### Nerdbank.Streams (MIT)

- **Copyright** © Andrew Arnott
- **License:** MIT
- **Home:** <https://github.com/AArnott/Nerdbank.Streams>
- **Package:** `Nerdbank.Streams` 2.10.69
- **Note:** Indirect dependency via OmniSharp.

### DryIoc (MIT)

- **Copyright** © Maksim Volkau
- **License:** MIT
- **Home:** <https://github.com/dadhi/DryIoc>
- **Note:** Indirect dependency via OmniSharp (dependency-injection container).

### System.Reactive (MIT)

- **Copyright** © .NET Foundation
- **License:** MIT
- **Home:** <https://github.com/dotnet/reactive>
- **Note:** Indirect dependency via OmniSharp.

### Guardant Software Licensing Kit (Proprietary)

- **Copyright** © AО «Актив-софт» / Guardant
- **License:** Guardant License Agreement (redistributable runtime)
- **Home:** <https://guardant.ru/>
- **Components used (v4.5.3):**
  - `grdlic.dotnet.core.dll` — managed .NET wrapper
  - `grdlic.dll` — native x64 runtime
- **Note:** Used only in the PRO edition for license enforcement. Both DLLs
  are redistributed with the VSIX under the terms of the Guardant License
  Agreement. See the full license text below.

---

## Build-only tools (NOT redistributed)

The following packages are used during the build process and are **not**
included in the distributed VSIX. Listed here for transparency only.

- **ANTLR 4 Build Tasks** (used when building the separate GPPL core, not the IDE consumer) (`Antlr4BuildTasks` 12.8.0, MIT, © Ken Domino)
  — generates parser/lexer from `GPPL.g4` at build time.
- **esbuild** (MIT, © Evan Wallace) — bundles the TypeScript client.
- **TypeScript** (Apache-2.0, © Microsoft) — compiler.
- **@vscode/vsce** (MIT, © Microsoft) — packages the VSIX.

---

# Full License Texts

## MIT License

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Applies to: `vscode-languageclient`, `OmniSharp.Extensions.*`,
`Microsoft.Extensions.*`, .NET Runtime, `Newtonsoft.Json`, `Nerdbank.Streams`,
`DryIoc`, `System.Reactive`, `Antlr4BuildTasks`, `@vscode/vsce`, `esbuild`,
`vscode-languageserver-protocol`, `vscode-languageserver-types`, `vscode-jsonrpc`,
`brace-expansion`, `balanced-match`.

---

## ISC License

Copyright notices for each package are listed above.

```
Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR
IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

Applies to: `minimatch`, `semver`.

---

## BSD 3-Clause License

```
Copyright (c) 2012-2020 The ANTLR Project. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

Applies to: `Antlr4.Runtime.Standard`.

---

## Guardant License Agreement

```
Утверждено
Приказом генерального директора
АО «Актив-софт»
№ 04-ЛС от 21.08.2018 г.

Лицензионное соглашение
на использование программных продуктов
и/или онлайн-сервисов Гардант (Guardant)
Редакция №2 от 21 августа 2018 г.
Настоящий документ представляет собой предложение Закрытого акционерного общества «Актив-софт» (далее - «Правообладатель») заключить соглашение на изложенных ниже условиях.

Прежде чем открыть пакет с программным продуктом и/или использовать его содержимое, и/или прежде чем загружать или устанавливать программный продукт и/или онлайн-сервис Гардант (Guardant), пожалуйста, внимательно прочитайте данное лицензионное соглашение.

Все указания по использованию программных продуктов и/или онлайн-сервисов Гардант (Guardant), предоставляемые АО «Актив-софт» подчиняются и будут подчиняться условиям, содержащимся в настоящем лицензионном соглашении.

Полный текст Лицензионного соглашения доступен на сайте Правообладателя:
https://guardant.ru

Runtime-библиотеки Guardant (`grdlic.dll`, `grdlic.dotnet.core.dll`)
распространяются в составе продукта в соответствии с условиями
Лицензионного соглашения АО «Актив-софт» (Guardant).
```

Applies to: Guardant Software Licensing Kit runtime DLLs (`grdlic.dll`, `grdlic.dotnet.core.dll`).

---

## Apache License 2.0

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of tracking or improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for describing the origin of the Work and
      reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Support. While redistributing the Work or
      Derivative Works thereof, You may choose to offer, and charge a
      fee for, acceptance of support, warranty, indemnity, or other
      liability obligations and/or rights consistent with this License.
      However, in accepting such obligations, You may act only on Your
      own behalf and on Your sole responsibility, not on behalf of any
      other Contributor, and only if You agree to indemnify, defend,
      and hold each Contributor harmless for any liability incurred by,
      or claims asserted against, such Contributor by reason of your
      accepting any such warranty or support.

   END OF TERMS AND CONDITIONS
```

Applies to: `Serilog`, `Serilog.Extensions.Logging`, `Serilog.Sinks.File`,
`MediatR`, TypeScript.

---

## Notes

- This document was updated on **2026-09-17** for **Community 1.5.5 and PRO 2.0.0-beta.6**.
- License data was extracted from NuGet package metadata (`.nuspec`) in
  the local NuGet cache and official upstream repositories.
- If you believe an attribution is missing or incorrect, please report it
  by opening an issue at
  <https://github.com/anzory/SolidCAM-GPPL-IDE/issues>.
- This file covers software redistributed **as binary form** inside the
  `.vsix` package. Build-time–only tools are listed for transparency but
  are not subject to attribution obligations under their respective licenses.

---

## Trademark Notice

- **"SolidCAM"** is a registered trademark of SolidCAM Ltd.
- **"GPPL"** refers to the General Post-Processor Language, a proprietary
  language specification used by SolidCAM products.
- This extension is an **unofficial, community-developed** project. It is
  **not produced by, endorsed by, sponsored by, or otherwise affiliated
  with SolidCAM Ltd**. References to "SolidCAM" and "GPPL" in this
  extension's name, description, and content are descriptive use to
  indicate compatibility — they do not imply any business or technical
  relationship with SolidCAM Ltd.
- All trademarks are the property of their respective owners.
