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

# Crash Bash documentation

Here follows a partial list of Crash Bash library
functions.

##### `_dir_exists`

Written to be the same as Crash Javascript,
it returns `y` or `n`.

In Javascript (but not in Bash because it's
slow), to be used in place of Bash' `-d`,
i.e.:

```bash
if [[ -d "/path/to/directory" ]]; then
  echo \
    "The directory exists."
fi
```

In Bash:

```bash
_target_directory_exists="$(
  _file_exists \
    "/path/to/directory")"
if [[ "${_target_directory_exists}" == "y" ]]; then
  echo \
    "The directory exists."
elif [[ "${_target_directory_exists}" == "n" ]]; then
  echo \
    "The directory doesn't exist."
fi
}
```

In Javascript:

```javascript
const
  _target_directory_exists =
    _file_exists(
      "/path/to/directory");
if ( _target_directory_exists ) {
  _echo(
    "The directory exists.");
}
```

##### `_file_append`

To be conformant with Javascript.
To be used in place of `>>`, but
really you shouldnt.

##### `_file_read`

To be conformant with Javascript,
alias for `cat`.

##### `_file_write`

To be used in place of `>`.

#### `_get_date_human`

Returns a date string in an human-readable
format.
Implemented the same in
[Crash Javascript](
  https://themartiancompany.github.io/crash-js-docs/Functions.html#_get_date_human).

#### `_get_lib`

Returns system library path using the
[`_get_usr`](
  Functions#_get_usr)
function.
Implemented verbatim in
[Crash Javascript](
  https://themartiancompany.github.io./crash-js-docs/Functions.md#_lib_get).

#### `_get_usr`

Checks where `env` with `command`,
considers `bin` its directory and
`usr` its parent.
In Crash Javascript it's either
the parent of the directory defined
in the `NODE_MODULES` environment
variable, which if defined and its
parent contains a `lib` directory
or either the parent of the return
of `ldconfig -p`.
For more information see
[Crash Javascript documentation](
  https://themartiancompany.github.io/crash-js-docs/Functions.md#_usr_get).

##### `_globals`

Sets a set of option and defines certain variables.
This function is to be called in any application
which imports the Crash Bash library.

##### `_global_get`

Written to keep compatibility with Javascript.
With no arguments it returns output of `env`,
with a string argument it returns the variable
corresponding to the string.
For more information see
[Crash Javascript documentation](
  https://themartiancompany.github.io/crash-js-docs/Functions.md#_global_get).

##### `_homedir_get`

Returns `HOME` environment variable,
so supposedly home directory location
path for the given platform. If not
we'll check.

##### `_json_read`

This Crash Javascript function reads
JSON files into a variable and it's
**not** implemented in Crash Bash.

It would be nice to have nestable
associative arrays (i.e. Python dictionaries or
Javascript objects) in GNU Bash but that's
not available currently. It's possible to
write something which reads a JSON file
into a set of variables in GNU Bash
but I'm not in the mood of doing it now.

##### `_lib_get`

Return the location of the system
libraries directory (i.e. `<usr>/lib`);
the value is obtained through `_get_usr`.
On Crash Javascript it's derived from
`ldconfig`. It should seamlessly
works cross-platform.

##### `_msg_error`

Error function for applications.
It takes the application name
from the `app_name` variable.
Implemented verbatim in
Crash Javascript.

##### `_msg_info`

Error function for applications.
It takes the application name
from the `app_name` variable.
Implemented verbatim in
Crash Javascript.

##### `_os_tmpdir`

In Crash Javascript this returns
`os.tmpdir` in Node.js environments
and `/tmp` in browser environments.
In Crash Bash it returns the parent
of a directory got from a dry run
of `mktemp`.

##### `_path_join`

In Crash Javascript it joins paths
but in Bash it would be so slow it
would be just to see.

##### `_range`

Equivalent to `range` in Python.

##### `_require`

In Crash Javascript this function
loads ES6 and Node.js modules from
anywhere they could be installed.
The equivalent in Bash is
to `source` a bash file set by
a `package.sh` in
`<usr>/lib/<require-argument>`.

##### `_run`

A function which runs commands
synchronously and asyncrously
with a timeout.
The implementation in the
[Crash Javascript](
  https://themartiancompany.github.io/crash-js-docs/Functions.html#_run)
calls not only commands but
also functions or methods.

##### `_sourced`

A `source` replacement to avoid
sourcing the same file multiple
times.
Not implemented in Javascript
I think.

##### `_spawn`

Just run the command.

##### `_spawn_async`

Just run the command but asynchronously.

##### `_usr_get`

Return the location of the user
tree directory (i.e. `<usr>`).
Alias for `_get_usr`

- [Documentation homepage](
    https://themartiancompany.github.io/crash-bash-docs)

This document is released under the terms of the
GNU Affero General Public License version 3.
