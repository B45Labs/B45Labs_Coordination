# B45 Labs | Coordination – Third-Party Notices

**Last updated:** 2026-12-21
**Applies to:** B45 Labs | Coordination 3.1.0 (Revit 2023, 2024, 2025, 2026, 2027 builds)

> Revised on 2026-12-21 for version 3.1.0. The versions below were checked against the
> files in the build output (R23 and R26 builds) and against the PackageReference pins of
> the Coordination projects, so transitive packages are reflected as shipped. Since the
> previous revision, `System.Security.Cryptography.Pkcs` moved from 10.0.10 to 10.0.13
> (it carried two published advisories), and its companions `Microsoft.Bcl.Cryptography`
> and `System.Formats.Asn1` moved with it. The other Microsoft packages stay on 10.0.10.
> The three components that entered the payload on 2026-07-23 are no longer marked as new.
>
> Also revised on 2026-12-21: the five spell-check dictionaries used by Check Spelling
> are now listed in their own section, and the license of `WeCantSpell.Hunspell` is
> corrected to the one its authors publish (a tri-license, not MIT).

This document lists the third-party components redistributed with the
B45 Labs | Coordination installer and their applicable licenses.

B45 Labs' own assemblies (`B45Labs_Coordination.dll`, `B45Labs.Shared.dll`,
`B45Labs.Connect.Sdk.dll`, `B45Labs.Connect.Contracts.dll`) are proprietary and
are not listed here. Platform components: the **Autodesk Revit API**
(`RevitAPI.dll`, `RevitAPIUI.dll`, referenced via the community
`Revit_All_Main_Versions_API_x64` NuGet package) and the **Microsoft .NET
runtime**: are referenced where present on the user's machine and are **not**
redistributed by this installer.

---

## Redistributed third-party libraries

| Component | Version | License | Source |
|---|---:|---|---|
| BouncyCastle.Cryptography | 2.5.0 | MIT | https://github.com/bcgit/bc-csharp |
| ClosedXML | 0.104.2 | MIT | https://github.com/ClosedXML/ClosedXML |
| ClosedXML.Parser | 1.2.0 | MIT | https://github.com/ClosedXML/ClosedXML.Parser |
| DocumentFormat.OpenXml (incl. `DocumentFormat.OpenXml.Framework.dll`) | 3.1.1 | MIT | https://github.com/dotnet/Open-XML-SDK |
| ExcelNumberFormat | 1.1.0 | MIT | https://github.com/andersnm/ExcelNumberFormat |
| RBush | 4.0.0 | MIT | https://github.com/viceroypenguin/RBush |
| Microsoft.Bcl.Cryptography | 10.0.13 | MIT | https://github.com/dotnet/runtime |
| Microsoft.Extensions.DependencyInjection.Abstractions | 10.0.10 | MIT | https://github.com/dotnet/runtime |
| Microsoft.Extensions.Logging.Abstractions | 10.0.10 | MIT | https://github.com/dotnet/runtime |
| Newtonsoft.Json | 13.0.3 | MIT | https://www.newtonsoft.com/json |
| PdfSharp (incl. Charting, BarCodes, Cryptography, Quality, Shared, Snippets, System, WPFonts) | 6.2.4 | MIT | https://github.com/empira/PDFsharp |
| SixLabors.Fonts | 1.0.0 | Apache-2.0 | https://github.com/SixLabors/Fonts |
| System.Data.SQLite (`System.Data.SQLite.dll` + `SQLite.Interop.dll`) | 1.0.119 | Public Domain / SQLite License | https://www.sqlite.org |
| System.Diagnostics.DiagnosticSource | 10.0.10 | MIT | https://github.com/dotnet/runtime |
| System.Formats.Asn1 | 10.0.13 | MIT | https://github.com/dotnet/runtime |
| System.IO.Packaging | 10.0.10 | MIT | https://github.com/dotnet/runtime |
| System.Security.Cryptography.Pkcs | 10.0.13 | MIT | https://github.com/dotnet/runtime |
| WeCantSpell.Hunspell | 7.0.1 | MPL 1.1 / GPL 2.0 or later / LGPL 2.1 or later (tri-license; B45 Labs uses it under the MPL 1.1 option, see below) | https://github.com/aarondandy/WeCantSpell.Hunspell |

> The **Revit 2023 / 2024** (net48) builds additionally ship the following
> Microsoft compatibility packages, all **MIT**-licensed and sourced from
> https://github.com/dotnet/runtime. They are absent from the net8 / net10
> (Revit 2025 / 2026 / 2027) builds, where the runtime provides them natively.
>
> | Component | Version |
> |---|---:|
> | `Microsoft.Bcl.AsyncInterfaces` | 10.0.10 |
> | `Microsoft.Bcl.HashCode` | 6.0.0 |
> | `System.Buffers` | 4.6.1 |
> | `System.Memory` | 4.6.3 |
> | `System.Numerics.Vectors` | 4.6.1 |
> | `System.Runtime.CompilerServices.Unsafe` | 6.1.2 |
> | `System.Security.AccessControl` | 6.0.1 |
> | `System.Security.Principal.Windows` | 5.0.0 |
> | `System.Threading.Tasks.Extensions` | 4.6.3 |
>
> `System.Security.AccessControl` and `System.Security.Principal.Windows` are the last
> versions Microsoft ever published for those packages; there is nothing newer to move to.

---

## Spell-check dictionaries (Check Spelling)

The **Check Spelling** command checks text in five languages. It uses the
`WeCantSpell.Hunspell` library (listed above) together with five Hunspell
dictionaries, each made of one `.dic` word list and one `.aff` affix file. The ten
files are built into `B45Labs_Coordination.dll` as embedded data, work fully offline,
and are used only to look up words. Their licenses allow use and redistribution free
of charge, including inside a free product that is not open source, as described
below. B45 Labs | Library does not include them.

| Language | Dictionary | Version | Author / maintainer | License | Source |
|---|---|---|---|---|---|
| English (en_US) | en_US Hunspell Dictionary, built from SCOWL | 2020.12.07 word list (affix file updated 2024-01-29) | Kevin Atkinson (SCOWL); affix file by Marco A.G. Pinto | Permissive notices of Kevin Atkinson and Benjamin Titze (copy and redistribute freely, keep the notice), Geoff Kuenning (BSD style), plus public domain sources | https://github.com/LibreOffice/dictionaries/tree/master/en |
| Spanish (es_ES) | RLA-ES, Spanish spell-checking dictionary | Not stated in the files | Santiago Bosio and the RLA-ES contributors | Triple license: GPL 3 or later, LGPL 3 or later, or MPL 1.1 or later (the user chooses one). B45 Labs uses the **MPL 1.1 or later** option | https://github.com/sbosio/rla-es |
| French (fr_FR) | French spelling dictionary "classique" (Dicollecte / Grammalecte) | 7.0 | Olivier R. and contributors | Mozilla Public License 2.0 | https://grammalecte.net/ |
| Portuguese, Brazil (pt_BR) | VERO, Verificador Ortografico Livre | 3.2 (October 2013) | Raimundo Santos Moura and contributors | Copyright (C) 2006-2013 Raimundo Santos Moura; GNU LGPL 3 and Mozilla Public License (the file header names both). B45 Labs honors **both** (see below) | https://github.com/LibreOffice/dictionaries/tree/master/pt_BR |
| Russian (ru_RU) | Russian spell checker for Hunspell | Not stated in the files | Alexander I. Lebedev; affix file line added by Laszlo Nemeth (2012) | BSD style license (full text below) | https://github.com/LibreOffice/dictionaries/tree/master/ru_RU |

The English, Spanish, Portuguese and Russian files are byte-for-byte the files published
in the LibreOffice dictionaries repository (https://github.com/LibreOffice/dictionaries).
The French files are the Dicollecte release 7.0. B45 Labs has not changed the word
lists or the rules of any of the five dictionaries.

### Where to get the source and the license texts

The dictionaries are plain text data files, so the complete corresponding source of
each one is the file itself. It can be obtained, unchanged, at the source address in
the table above. The licenses are published at:

- Mozilla Public License 1.1: https://www.mozilla.org/en-US/MPL/1.1/
- Mozilla Public License 2.0: https://www.mozilla.org/en-US/MPL/2.0/
- GNU Lesser General Public License 3: https://www.gnu.org/licenses/lgpl-3.0.html

B45 Labs uses the Spanish dictionary under the Mozilla Public License. The Portuguese
dictionary names two licenses in its header (GNU LGPL 3 and the Mozilla Public License),
and B45 Labs honors both: the file is kept unchanged as a separate data file, its complete
source is the file itself at the address above, its copyright line and both license names
are kept in this document, and both license texts are linked above. Only these data files
stay under their own licenses; this does not extend to `B45Labs_Coordination.dll` or to
any other B45 Labs file. The French dictionary header
also carries this notice: "This Source Code Form is subject to the terms of the Mozilla
Public License, v. 2.0. If a copy of the MPL was not distributed with this file, You can
obtain one at http://mozilla.org/MPL/2.0/."

### English (en_US) notices

The English word lists are based on SCOWL (Spell Checker Oriented Word Lists) and
related sources. The notices required by their authors follow.

```
Copyright 2000-2018 by Kevin Atkinson

Permission to use, copy, modify, distribute and sell these word lists, the
associated scripts, the output created from the scripts, and its documentation
for any purpose is hereby granted without fee, provided that the above
copyright notice appears in all copies and that both that copyright notice and
this permission notice appear in supporting documentation. Kevin Atkinson makes
no representations about the suitability of this array for any purpose. It is
provided "as is" without express or implied warranty.
```

```
Copyright 2000-2016 by Kevin Atkinson
Copyright 2016 by Benjamin Titze

Permission to use, copy, modify, distribute and sell this array, the associated
software, and its documentation for any purpose is hereby granted without fee,
provided that the above copyright notice appears in all copies and that both
that copyright notice and this permission notice appear in supporting
documentation. Kevin Atkinson and Benjamin Titze make no representations about
the suitability of this array for any purpose. It is provided "as is" without
express or implied warranty.
```

```
Copyright 1993, Geoff Kuenning, Granada Hills, CA
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
3. All modifications to the source code must be clearly marked as such. Binary
   redistributions based on modified source code must be clearly marked as
   modified versions in the documentation and/or other materials provided with
   the distribution.
(clause 4 removed with permission from Geoff Kuenning)
5. The name of Geoff Kuenning may not be used to endorse or promote products
   derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY GEOFF KUENNING AND CONTRIBUTORS ``AS IS'' AND ANY
EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL GEOFF KUENNING OR CONTRIBUTORS BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

The 12Dicts and Supplement lists (Alan Beale), the Moby Words II lists (Grady Ward), the
UK English Wordlist With Frequency Classification (Brian Kelk), the Census name files
and the Jargon File word lists that feed SCOWL are in the public domain. The inflection
data of SCOWL uses WordNet 1.6, Copyright 1997 by Princeton University, all rights
reserved, under the WordNet license (https://wordnet.princeton.edu/license-and-commercial-use).
The full list of sources and notices is in the README published with the dictionary:
https://github.com/LibreOffice/dictionaries/blob/master/en/README_en_US.txt

### Russian (ru_RU) notice

```
Copyright (c) 1997-2008, Alexander I. Lebedev
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:
* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.
* Modified versions must be clearly marked as such.
* The name of Alexander I. Lebedev may not be used to endorse or promote
  products derived from this software without specific prior written
  permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

The Russian dictionary was modified once upstream: Laszlo Nemeth added a `TRY` line to
`ru_RU.aff` on 2012-08-24 to improve suggestions. B45 Labs ships the file as published.

### Spanish (es_ES), French (fr_FR) and Portuguese (pt_BR) notices

- **Spanish:** "Diccionario para correccion ortografica en espanol de LibreOffice/Apache
  OpenOffice", RLA-ES (Recursos Linguisticos Abiertos del Espanol), developed initially by
  Santiago Bosio. Distributed under a triple license (GNU GPL 3 or later, GNU LGPL 3 or
  later, MPL 1.1 or later); the user may choose which one to use. B45 Labs uses it under
  MPL 1.1 or later. Details: https://github.com/sbosio/rla-es/blob/master/LICENSE.md
- **French:** French spelling dictionaries by Olivier R. and contributors (Jean-Luc T.,
  Sylvain P., Laurent Dubois, Dominique Pelle and others), licensed under the Mozilla
  Public License 2.0. Project site: https://grammalecte.net/
- **Portuguese (Brazil):** VERO - Verificador Ortografico Livre, version 3.2,
  Copyright (C) 2006-2013 Raimundo Santos Moura (raimundo.smoura@gmail.com), with many
  collaborators. Licensed under the GNU LGPL 3 and the Mozilla Public License. Project
  page: http://pt-br.libreoffice.org/projetos/projeto-vero-verificador-ortografico/

### Hunspell library tri-license (WeCantSpell.Hunspell)

`WeCantSpell.Hunspell` was ported from the Hunspell spell checker and keeps its license:
the Mozilla Public License 1.1, the GNU General Public License 2.0 or later, or the GNU
Lesser General Public License 2.1 or later, at the choice of the recipient. B45 Labs uses
it under the **Mozilla Public License 1.1** and ships it unmodified as a binary
(`WeCantSpell.Hunspell.dll`). Its source code is available at
https://github.com/aarondandy/WeCantSpell.Hunspell. Copyright (C) 2002-2005 Kevin Hendricks
and Laszlo Nemeth (the initial developers of MySpell and Hunspell) and contributors; the
.NET port is by Aaron Dandy.

---

## License texts

### MIT License

Applies to BouncyCastle.Cryptography, ClosedXML, ClosedXML.Parser,
DocumentFormat.OpenXml, ExcelNumberFormat, RBush, Newtonsoft.Json, PdfSharp,
and the Microsoft `Microsoft.Extensions.*`, `System.*`, and
`Microsoft.Bcl.*` packages listed above.

```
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

Copyright holders (non-exhaustive):
- BouncyCastle.Cryptography: Copyright (c) The Legion of the Bouncy Castle Inc. (https://www.bouncycastle.org)
- ClosedXML / ClosedXML.Parser: Copyright (c) ClosedXML contributors
- DocumentFormat.OpenXml: Copyright (c) .NET Foundation and Contributors
- ExcelNumberFormat: Copyright (c) Anders Marzi Tornblad
- RBush: Copyright (c) viceroypenguin and contributors
- Newtonsoft.Json: Copyright (c) James Newton-King
- PdfSharp: Copyright (c) empira Software GmbH
- Microsoft.Extensions.* / System.* / Microsoft.Bcl.*: Copyright (c) .NET Foundation and Contributors

### Apache License 2.0 (SixLabors.Fonts)

SixLabors.Fonts 1.0.0 is licensed under the **Apache License, Version 2.0**.
The full license text is available at https://www.apache.org/licenses/LICENSE-2.0.
It is redistributed here in unmodified binary form; the corresponding source is
available at https://github.com/SixLabors/Fonts.

Copyright (c) Six Labors.

### SQLite (System.Data.SQLite)

SQLite is in the **Public Domain**. The System.Data.SQLite ADO.NET wrapper is
distributed under the same terms. See https://www.sqlite.org/copyright.html.

---

## Questions

For questions about licensing or third-party components in
B45 Labs | Coordination, contact:

- **Vendor:** B45 Labs
- **Email:** support@b45labs.com
