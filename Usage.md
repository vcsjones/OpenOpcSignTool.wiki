Usage
=====

# Overview

OVST is designed to have commands specified in the structure of `OpenVsixSignTool.exe <command name> [<command options>] <vsix package>`. For any command, `OpenVsixSignTool <command name> --help` can be used to get additional information about the command and options.

# `sign`

The sign command is used to sign, or resign, a VSIX package. It can optionally specify a timestamp to the signature if a timestamp server is specified in the options.

#### Specifying a Certificate

* `--sha1`: This command option can be used to specify the SHA1 thumbprint of a certificate in the certificate store to sign the VSIX package with. The certificate must be in the Current User's certificate store in the Personal store. Note that with this option, it is possible that CryptoAPI, CNG, or any additional middleware for the private key of the certificate may require additional user input, such as a pin or password. This should be considered in automated build environments.

* `--certificate` This command option specifies a PFX on disk to sign the VSIX with. In some circumstances, a PFX may require additional user input, such as a pin or a password if the private key is not in the PFX itself. This scenario is rather atypical. If a password is required for the PFX itself, use the `--password` command line option.

These two options are mutually exclusive. Either one must be specified, but not both. The `--password` option may only be specified with the `--certificate` option.

#### Timestamping

OVST may timestamp the signature. Timestamping makes the signature on the VSIX live beyond the date the signing certificate expires. 

>*Note*: Even if `-ta` is used to specify a SHA1 digest algorithm for the timestamp, the timestamp server must still be an RFC3161 compliant timestamp server. "Authenticode" style time stamp servers are not supported by VSIX signing.

