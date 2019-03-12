


# Setup minishift and Eclipse Che

## Installation

follow https://docs.okd.io/latest/minishift/getting-started/preparing-to-install.html

## Configuration

```
$ minishift config set memory 6G
$ minishift addons enable che
$ minishift addons enable admin-user
$ minishift addons enable registry-route
```
config change is only applied after minishift delete, minishift start
addons will be enabled after minishift start or minishift addons apply …


## Create Workspace and open sample project

### Login into Minishift web console

Open minishift web console. You can atomically open web console within your default system internet browser by executing:
`$ minishift console`

Login as developer with a free chosen password. Go to the mini-che project in the right navigation under *My Projects*. Expand the survey under the Che application and click on the `http://che-mini-che.<<your Minishift if>>.nip.io` link.

### Use Che IDE to create workspace

In the new workspace wizard enter a name, select stack `Blank`, click `Create&Open`.

After Che has finished loading the workspace use Workspace/Import Project/Version Control/GIT/URL: `https://github.com/GrannyOlli/bdr-labdays.git` to load the sample project

To start the project create a new run command as:
```
cd ${current.project.path} && mvn spring-boot:run
```

After starting the project will be available in the workspace container, open OpenShift Console, goto _mini-che_ Project, unfold workspace container for details, see networking/routes external and pick the one that refers to port 8080.

## Build container image from within Che IDE

If your project was build and running well, you could prepare a maven command, to create a image from within the workspace by using maven plugins.

### Build container image by fabric8-maven-plugin

This method could be used on any host, which has a OpenShift client (oc) or a Kubernetes API accessible.

The following code should be inserted to the pom.xml:
```java
  <build>
        <plugins>
            <plugin>
                <groupId>io.fabric8</groupId>
                <artifactId>fabric8-maven-plugin</artifactId>
                <version>3.5.42</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>resource</goal>
                            <goal>build</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <properties>
        <java.version>1.8</java.version>
        <fabric8.build.strategy>s2i</fabric8.build.strategy>
        <fabric8.mode>openshift</fabric8.mode>
    </properties>
```

### Build container image by docker-maven-plugin

This method could be used on any host, which has all build requirements and a local docker installation.