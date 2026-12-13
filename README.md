# ph-oton-bootstrap4

<!-- ph-badge-start -->
[![Sonatype Central](https://maven-badges.sml.io/sonatype-central/com.helger.photon/ph-oton-bootstrap4-parent-pom/badge.svg)](https://maven-badges.sml.io/sonatype-central/com.helger.photon/ph-oton-bootstrap4-parent-pom/)
[![javadoc](https://javadoc.io/badge2/com.helger.photon/ph-oton-bootstrap4/javadoc.svg)](https://javadoc.io/doc/com.helger.photon/ph-oton-bootstrap4)

> If this project saved you some time or made your day a little easier, a star would mean a lot — it helps others find it too.
<!-- ph-badge-end -->

This set of Java libraries forms a package to build Java web applications.

Contained subprojects are:
* ph-oton-bootstrap4 - Java Wrapper for the Bootstrap 4 controls
* ph-oton-bootstrap4-uictrls - special UI controls for Bootstrap 4
* ph-oton-bootstrap4-pages - predefined UI pages with Bootstrap 4 styling
* ph-oton-bootstrap4-stub - Servlet stub for Bootstrap 4 web applications
* ph-oton-bootstrap4-demo - a standalone demo web application to be run in Tomcat or in provided Jetty
* ph-oton-bootstrap4-bom - Bill of Materials (BOM) containing all ph-oton-bootstrap4 artifacts (since 10.2.5)

# Requirements

* Java 17+ is required for building 
* Application server requirement JakartaEE 10:
    * At least Tomcat 10.1
    * Jetty 12.x with AnnotationConfiguration enabled
      
## Maven usage

Replace `x.y.z` with the effective version number.

```xml
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.helger.photon</groupId>
        <artifactId>ph-oton-bootstrap4-bom</artifactId>
        <version>x.y.z</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
```

Note: prior to v10.2.5 there was no dedicated BOM and `ph-oton-bootstrap4-parent-pom` had to be imported instead.

### Bootstrap 4

To use Bootstrap 4 front end use:

```xml
  <dependencies>
    <dependency>
      <groupId>com.helger.photon</groupId>
      <artifactId>ph-oton-bootstrap4-stub</artifactId>
    </dependency>
  </dependencies>
```

See the submodule `ph-oton-bootstrap4-demo` for a working example project with Bootstrap 4 UI.

## News and noteworthy

v10.2.6 - work in progress
* Requires at least ph-commons 12.9.2
* Added the new class `CPhotonBootstrap4Version` in `ph-oton-bootstrap4` with the constants `BUILD_VERSION` and `BUILD_TIMESTAMP`, read from the build-time generated `ph-oton-bootstrap4-version.properties`

v10.2.5 - 2026-11-14
* Added the new BOM artifact `ph-oton-bootstrap4-bom` that contains only the ph-oton-bootstrap4 artifacts.
  It should be used instead of `ph-oton-bootstrap4-parent-pom` for importing.
* Importing `ph-commons-bom`, `ph-web-bom`, `ph-oton-bom` and `ph-oton-icon-bom` instead of the respective parent POMs

v10.2.4 - 2026-11-11
* Requires at least ph-oton 10.8.0
* Requires at least ph-commons 12.6.0
* **Incompatible change**: `BootstrapPagesMenuConfigurator.addAppInfoItems`, the constructors of `BasePageAppInfoWebSiteResourceBundles` and its method `getResBundleMgr ()` now use `IWebSiteResourceBundleManager` instead of `WebSiteResourceBundleManager`.
  This is source compatible but requires a recompilation.
  See [phax/ph-oton#59](https://github.com/phax/ph-oton/issues/59)

v10.2.3 - 2026-11-04
* Updated to ph-oton 10.7.0
* The module `ph-oton-bootstrap4-demo` is no longer published to Maven Central

v10.2.2 - 2026-09-04
* Updated to ph-oton 10.5.0

v10.2.1 - 2026-08-30
* Updated to ph-oton 10.4.0 - contains DataTables 3.0.2 and the current plugin versions

v10.2.0 - 2026-07-27
* Updated to ph-oton 10.3.0
* Using ph-oton-icon 1.0.1
* Removed OSGI bundling

v10.1.3 - 2026-04-12
* Removed the `z-index` from CSS `.sticky-bottom`

v10.1.2 - 2026-02-21
* Updated to ph-oton 10.2.0

v10.1.1 - 2026-01-10
* Updated to ph-oton 10.1.2
* Added `sticky-bottom` CSS class
* Made sure all package names are "bootstrap4" and not just "bootstrap"

v10.1.0 - 2025-11-16
* Updated to Jetty 12.1.4
* Updated to ph-commons 12.1.0
* Using JSpecify annotations
* Slightly improved the page with the scheduled actions
* Fixed an NPE in the "System Information / Security" page, if the file `{java.home}/lib/security/java.security` does not exist

v10.0.0 - 2025-08-25
* Requires Java 17 as the minimum version
* Updated to ph-commons 12.0.0
* Updated to Jetty 12.1.0
* Extracted from ph-oton

---

My personal [Coding Styleguide](https://github.com/phax/meta/blob/master/CodingStyleguide.md) |
It is appreciated if you star the GitHub project if you like it.
