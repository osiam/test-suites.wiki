If you want to run the OSIAM tests as "deployed" master version ([https://github.com/osiam/test-suites](https://github.com/osiam/test-suites)) all 
dependencies will be loaded automatically from Maven. 

I you want to run the tests as develop ([https://github.com/osiam/test-suites/tree/develop](https://github.com/osiam/test-suites/tree/develop)) you need to load and to install all depend SNAPSHOT projects by yourself.

To do this please follow the described steps:

(described for Linux)
Open a console and go to the folder where you want to clone the repositories. Now copy the ssh keys of the depending projects on github which can be found at [https://github.com/osiam](https://github.com/osiam).


* Scim-schema: [https://github.com/osiam/scim-schema](https://github.com/osiam/scim-schema)
* Sever: [https://github.com/osiam/server](https://github.com/osiam/server)
* connector4java: [https://github.com/osiam/connector4java](https://github.com/osiam/connector4java)


Next clone the projects:

```
git clone git@github.com:osiam/scim-schema.git
git clone git@github.com:osiam/server.git
git clone git@github.com:osiam/connector4java.git
```
Then switch to 3 folders and install them
```
- scim-schema, server and connector4java
```
with
```
mvn clean install
```

Now all projects are locally installed on your computer and your OSIAM test can connect to them.