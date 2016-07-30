# Online

The current version of skysail webconsole can be seen at <http://85.25.22.126:2002>; this link should work most of the time.

# Locally

There are two ways to have a look into skysail webconsole locally: Either with an existing OSGi runtime, where you simply add the webconsole bundle or, for testing purposes, there is a standalone version which comes bundled with an OSGi runtime.

## Installation into existing runtime

* Start an OSGi framework where you have access to the console (e.g. ./eclipse -console)
* to use the current build, run "install http://jenkins.twentyeleven.de/job/skysail-webconsole/ws/cnf/release/webconsole.all/webconsole.all-0.1.13.jar" in the console
* get the bundle id of the new webconsole bundle (e.g. by running "ss" (equinox) or "lb" (felix)
* start the bundle: "start &lt;bundleId&gt;"
* point your browser to "http://localhost:2002" (sorry, port is fixed for now)

## Standalone version

For testing purposes, you can simply download the following file: <http://jenkins.twentyeleven.de/view/webconsole/job/skysail-webconsole.all.standalone.export/ws/webconsole.all/generated/distributions/executable/webconsole.all.standalone.jar> and run it from the console like this:

    java -jar webconsole.all.standalone.jar

Then point your browser to 

    http://localhost:2002




