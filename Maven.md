
# Run test group in Jenkins.
1. In code:
 - create test group interface. (For example TestForRun in pacage com.test.testgroups)

2. In Maven POM
In <profiles> add required profile to run the test group
```
        <profile>
            <id>testForRun</id>
            <build>
                <plugins>
                    <plugin>
                        <groupId>org.apache.maven.plugins</groupId>
                        <artifactId>maven-surefire-plugin</artifactId>
                        <version>2.15</version>
                        <configuration>
                            <encoding>UTF-8</encoding>
                            <argLine>-Dfile.encoding=UTF-8</argLine>
                            <groups>com.test.testgroups.TestForRun</groups>  // interaface frome step 1.
                            <redirectTestOutputToFile>false</redirectTestOutputToFile>
                            <parallel>classes</parallel>
                            <threadCount>1</threadCount>
                            <forkCount>1</forkCount>
                            <reuseForks>false</reuseForks>
                        </configuration>
                    </plugin>
                </plugins>
            </build>
        </profile>
```

3. In Jenkins on building step use clean surfire with parameters
```
clean surefire-report:report -Dstend="$stend" -P"$test" -Dmaven.clean.failOnError=false
```
4. In Jenkins on tab General choose Parametrized build. Set name test and variable testForRun.