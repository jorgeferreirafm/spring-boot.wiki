# How to create a Maven Repository using GitHub

This tutorial explains how to create a remote repository using GitHub.

1. Define the Distribution Management Repository

    `<distributionManagement>`
    	`<repository>`
    		`<id>internal.repo</id>`
    		`<name>Temporary Staging Repository</name>`
    		`<url>file://${project.build.directory}/mvn-repo</url>`
    	`</repository>`
    `</distributionManagement>`

2. Configure the maven deployment plugin 

    `<plugin>`
    	`<artifactId>maven-deploy-plugin</artifactId>`
    	`<version>2.8.1</version>`
    	`<configuration>`
    		`<altDeploymentRepository>internal.repo::default::file://${project.build.directory}/mvn-repo</altDeploymentRepository>`
    	`</configuration>`
    `</plugin>`

3. Define the GitHub credentials in the ~/.m2/settings.xml file

    `<settings>`
      `<servers>`
        `<server>`
          `<id>github</id>`
          `<username>YOUR-GITHUB-USERNAME</username>`
          `<password>YOUR-GITHUB-PASSWORD</password>`
        `</server>`
      `</servers>`
    `</settings>`


4. Configure the server profile to be used to authenticate

    `<properties>`
             `<github.global.server>github</github.global.server>`
    `</properties>`


5. Configure the site maven plugin

    `<plugin>`
             `<groupId>com.github.github</groupId>`
             `<artifactId>site-maven-plugin</artifactId>`
             `<version>0.8</version>`
             `<configuration>`
                  `<!-- git commit message -->`
                  `<message>Maven artifacts for ${project.version}</message>`
                  `<!-- disable webpage processing -->`
                  `<noJekyll>true</noJekyll>`
                  `<!-- matches distribution management repository url above -->`
                  `<outputDirectory>${project.build.directory}/mvn-repo</outputDirectory>`
                  `<!-- remote branch name -->`
                  `<branch>refs/heads/mvn-repo</branch>`
                  `<!-- If you remove this then the old artifact will be removed and new `
                   `one will replace. But with the merge tag you can just release by changing `
                                                `the version -->`
                  `<merge>true</merge>`
                  `<includes>`
                    `<include>**/*</include>`
                    `</includes>`
                    `<!-- github repo name -->`
                    `<repositoryName>spring-boot</repositoryName>`
                    `<!-- github username -->`
                    `<repositoryOwner>YOUR-GITHUB-USERNAME</repositoryOwner>`
              `</configuration>`
              `<executions>`
                  `<execution>`
                        `<goals>`
                             `<goal>site</goal>`
                        `</goals>`
                        `<phase>deploy</phase>`
                  `</execution>`
              `</executions>`
    `</plugin>`


To use any dependency included in this repository, please include the folowing repository dependency:

    `<repositories>`
        `<repository>`
            `<id>YOUR-PROJECT-NAME-mvn-repo</id>`
            `<url>https://raw.github.comYOUR-GITHUB-USERNAME/YOUR-PROJECT-NAME/mvn-repo/</url>`
            `<snapshots>`
                `<enabled>true</enabled>`
                `<updatePolicy>always</updatePolicy>`
            `</snapshots>`
        `</repository>`
    `</repositories>`
