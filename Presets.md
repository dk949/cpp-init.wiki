CMake presets are a way to simplify the configuration process.

4 presets are provided:

* `default`
  * The default preset uses the `Ninja` generator, enables `ccache` and compile commands.
* `ninja`
  * Like the default preset, but with no caching or compile commands.
* `make`
  * Like `ninja`, but using the `Unix Makefiles` generator.
* `ci`
  * Provides a convenient way to configure the project for CI