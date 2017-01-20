Adding a new Kura bundle to the Kura distribution requires:

* Add the project itself to the `kura` directory
* `kura/manifest_pom.xml`
 * Add the project to the `<modules>` list
* `kura/distrib/config/kura.build.properties`
 * Add the bundle and maven version to the list
* `kura/distrib/pom.xml`
 * Add the dependency to the `artifactItem` list
 * Add the file to the `move` list
 * Add the file to the `copy` list
* `kura/distrib/src/main/ant/build_equinox_distrib.xml`
 * Add a start entry to one of the `config` targets
 * Add a zip entry to one of the `jar` targets
 * Add a copy to one of the `jar-win` targets
* `karaf/features`
 * Add this bundle with its maven coordinates to one of the features (runtime, core, linux)