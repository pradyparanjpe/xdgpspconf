# Changes in v1.2.0
## Additions
- ``ConfDisc.get_conf`` discovers project-prefixed environment variables as the dominant ``'ENV'`` configuration source.
- ``ConfDisc.read_config`` and ``ConfDisc.flat_config`` accept ``deep_merge=True`` to recursively merge nested configuration dictionaries.
- Parse TOML configuration with the standard-library `tomllib` module.
- Serialize TOML configuration with `tomlkit`.
- Use YAML as the default configuration writing format, with unindented list markers.

# Changes in v1.1.1
## Additions
- Flat_config: simply returns cascaded configuration without the filename extras and the hierarchy..

## dropped
- Python < v3.10
- `ini` configuration support; since it is not standard.


## Additions
- Format: Default format to read/write config files.
- INI Configuration: In addition to the default `str`, config parser (`ini`) interpretes `bool`, `int`, `float`, `list` and `dict` data types with structures of these data types inside `list` and `dict`.
- Configuration location: search `$XDG_CONFIG_HOME/<project>rc`

# Changes in v1.0.0

## Dropped

- Python <= v3.7
- ``FsDisc`` in favour of ``BaseDisc``
- Following `<loc>` functions (old) are now properties (new) with default ``cname = config``. For custom ``cname``, use function ``get_<loc>()``.
  - ``user_xdg_loc``
  - ``improper``
  - ``root_xdg_loc`` 
    
## Additions
- Configuration format `JSON`.
- File named ``config`` without extension is recognized.

## Changes
- Documentation style: ~~google~~ -> numpy
- Sphinx autodoc: ~~sphinx-panels~~ -> sphinx-tabs
- Source code layout: ~~flat-layout~~ -> src-layout
- ``xdgpspconf.config.ConfDisc.write_config`` raises ``FailedWriteError`` on ultimate failure.

# Changes in v0.2.1

- yaml safe_dump is used to dump configuration to correspond to safe_load.
- user must ensure serial nature of safe_dump.
- utils ``xdgpspconf.utils.serial_secure_seq`` and ``xdgpspconf.utils.serial_secure_map`` may help.
- Deprecated ``FsDisc``, use ``BaseDisc`` instead.
  - ``DataDisc``, ``StateDisc``, ``CacheDisc`` are pre-configured.
- Corresponding tests and documentation updates.

# Changes in v0.2.0

- Reordered dominance order.
  - XDG locations dominant over improper.
- Standard ``PERMARGS`` can be imported from ``xdgpspconf.utils``.
- some `**kwargs` from ``xdgpspconf.base`` and ``xdgpspconf.config`` are handled as optional parameters.
- **BUGFIX**: make parent directory for config writing if absent. 
