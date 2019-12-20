[Beat Package Compiler](Beat-Package-Compiler) has dependencies on contents of some artifacts in the Beats repository:

- `config.yaml` contains descriptions of Beaats taken from `README.txt`.
- Contents of `LICENSE.txt` file it its entirety. This file is temporarily massaged into `.rtf` format installer expects.
- Directory names (`kibana`, `module`, `modules.d`, `monitors.d`) are tagged in `config.yaml` in this repository as "mutable" and installed into a location with write/modify access by non-elevated users.
- `published_name`, `published_url` entries embedded by signtool during code signing.
- `published_binaries` containes list of binaries to be code signed.
  
See [config.yaml](https://github.com/elastic/elastic-stack-installers/blob/master/src/config/config.yaml) for more information.

