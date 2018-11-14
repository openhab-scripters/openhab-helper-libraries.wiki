These are the steps I have taken to get `pip` going in the openHAB Docker container. They should work for any deployment with tweaking of the relevant paths.

To use pip, you must be running Jython v2.7.1 (downloaded from here: http://search.maven.org/remotecontent?filepath=org/python/jython-standalone/2.7.1/jython-standalone-2.7.1.jar). This is not compatible with Esper, so be sure to remove all of these files before upgrading (this problem should go away a new directory structure proposed), ie:
```
rm -rf ./automation/jsr223/000_components/000_Esper.py ./automation/lib/python/esper
```

With v2.7.1 installed, we can run the Jython from the openHAB installation to install `pip`
```
java -jar /openhab/conf/automation/jython/jython-standalone-2.7.1.jar -m ensurepip
```

Important: Do **not** upgrade pip, v18.1 in Jython/openHAB appears to have issues with some packages, v9.0.1 continues to work OK.

Ignore errors such as:
```
  Failed to open /openhab/conf/automation/jython/bin/jython
```
This is pip/Python trying to run `jython` as a shell application, which as it's running in Java won't work (there's probably an easy solution using a wrapper script, but as the only goal is to install packages, I have not done any work to make this happen)

You can then install any (pure Python) packages you want, for example, to install Requests (**Note:** Unfortunately Requests does not work within openHAB due to some sort of name collision):
```
java -jar /openhab/conf/automation/jython/jython-standalone-2.7.1.jar -m pip install requests
```

Note: you may have to restart openHAB to get access to the new libraries as the module cache is not reloaded. If nothing has attempted to import the module, it should just work with a reload of the script, however a full restart of the openHAB container is safest to ensure it's pulling all of the new modules in.