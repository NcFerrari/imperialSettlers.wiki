# Veškeré info a poznámky ke kódu

## Backend - popis použitých dependencí a pluginů

V prvé řadě se globálně (v parent pom) používá lombok napříč všemi muduly.
...
<lombok.version>1.18.42</lombok.version>
...
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>${lombok.version}</version>
</dependency>

Plugin pro tento modul nepoužívám přes ideu, ale přes maven

<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.11.0</version>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>

