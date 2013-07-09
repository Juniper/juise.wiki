<!---
# $Id$
#
# Copyright 2013, Juniper Networks, Inc.
# All rights reserved.
# This SOFTWARE is licensed under the LICENSE provided in the
# ../Copyright file. By downloading, installing, copying, or otherwise
# using the SOFTWARE, you agree to be bound by the terms of that
# LICENSE.
#-->

## The `juise` Command

The juise command can be used for several distinct purposes:

- Testing "commit" scripts
- Testing "op" scripts
- Running "op" scripts off box
- Servicing NETCONF requests (as a NETCONF server)
- Servicing CGI requests (under a web server)

### Argument Processing

juise commands are of the form:

```
juise [options] [[user]@target] script-name [name value]*
```

`options` select the mode of operations and alter the behavior of that
mode.  `user@target` indicates a default user and target device for
the script, used for `jcs:invoke()` and `jcs:open()` calls.  The
`script-name` gives the name of the script to be executed.  For "op"
scripts, the name can be followed by `name value` argument pairs.

See the [manual](http://juniper.github.io/juise/juise-manual.html#syntax)

### Testing "commit" scripts

Use the "-c" option to test commit scripts.

### Testing "op" scripts
### Running "op" scripts off box
### Servicing NETCONF requests (as a NETCONF server)
### Servicing CGI requests (under a web server)

