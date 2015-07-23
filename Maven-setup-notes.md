Maven artifacts are currently deployed into GitHub itself, and can be found [here](https://github.com/DICE-UNC/DICE-Maven)

In order to deploy to Maven, one must check that repo out, and then add settings.xml configuration so that a mvn deploy command places the artifacts in that local Git repo.  This can be done in your settings.xml like so

```XML


 <profile>
                        <id>git-dice</id>
                        <properties>
                                <git.repo.root>/Users/mikeconway/Documents/DICE-Maven</git.repo.root>
                        </properties>
                </profile>


```

Remember to activate that profile in your settings!