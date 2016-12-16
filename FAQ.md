# Frequently asked questions

**How can I mix my own layer.xml with generated layer?** Look at the sample project: just define your layer in [manifest](https://github.com/radimk/gradle-nbm-plugin/blob/master/samples/standalone/src/main/nbm/manifest.mf) file.

**Annotation processor used in build fails to find project resources. How can I fix that?** Add following snippet to your `build.gradle`

    compileJava {
      options.compilerArgs = ['-sourcepath', "$project.projectDir/src/main/resources"]
    }

**Multi-module setup and auto-update-center?** Take a look at [guai's example](https://github.com/guai/gradle-nbm-plugin/commit/bd4d960e7a7d007869740fb24bc550506fd230fb) or possibly in the future [netbeans-gradle-project](https://github.com/kelemen/netbeans-gradle-project) can have more complete example.