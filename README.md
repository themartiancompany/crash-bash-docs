[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)


# Crash Bash documentation

The
[Crash Bash library](
  https://crash-bash.humaninstrumentalityproject.org)
has been written because
its authors wanted to be able to write full
GNU Bash command-line software with a brief amount of
lines.

It includes functions useful to write GNU Bash
commands which are full-fledged applications
seamlessly.

In order to minimize the code difference between
GNU Bash code and Javascript code, the
[Crash Javascript](
  https://github.com/themartiancompany/crash-js)
library has been written as well, which includes
same Crash Bash functions as well as the missing
Bash commands/functions counterpart in Javascript.

- [Functions](
    Functions.rst)
- [Manual pages](
    https://crash-bash.man.humaninstrumentalityproject.org)

A mirror of the HTML on
[`crash-bash.docs.humaninstrumentalityproject.org`](
  )
documentation is available on the [Github Pages](
  https://themartiancompany.github.io/crash-bash-docs)
of The Martian Company's source code mirror at
[`themartiancompany/crash-bash-docs`](
  https://github.com/themartiancompany/crash-bash-docs).


### Installation

The documentation can be built and installed
locally using GNU Make

```bash
make
make \
  install
```

### License

This documentation is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License
version 3.

- [Documentation Authors](
    AUTHORS.rst)

