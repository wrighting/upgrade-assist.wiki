
#Mapping file

In some cases you will want to monitor files in the source, this can be done using a mapping file.

Probably best explained with some examples

## Extend existing class

The beans are referred to via their id
The reference-bean-id is the id of the class which is being extended

    {
        "beans": {
                "custom-mail": {
                    "reference-bean-id": "mail"
                }
        }
    }

This gives output like this:
    BeanDef in all versions:emailService
    Bean definitions match
    Custom class is being used:org.wrighting.alfresco.email.server.CustomEmailServiceImpl
    Checking java for:org.alfresco.email.server.EmailServiceImpl org.alfresco.email.server.EmailServiceImpl

    You need to check: /home/user/git/my-alfresco-extensions/wrighting-email/src/main/java/org/wrighting/alfresco/email/server/CustomEmailServiceImpl.java
    Different java between versions
    Old file:/home/user/git/upgrade-assist/alfresco/alfresco-open-mirror/5.0.d/repo/root/projects/repository/source/java/org/alfresco/email/server/EmailServiceImpl.java
    New file:/home/user/git/upgrade-assist/alfresco/alfresco-open-mirror/5.1.g/repo/root/projects/repository/source/java/org/alfresco/email/server/EmailServiceImpl.java


## Java with the same functionality as webscripts

Example create a java service that can be used to upload an avatar. This is normally done by a number of webscripts.

    {
        "beans": {
                "avatarService": {
                    "files": [
                                "/templates/webscripts/org/alfresco/slingshot/profile/avatar.get.js",
                                "/templates/webscripts/org/alfresco/slingshot/profile/uploadavatar.post.js"
                            ]
                }
        }
    }

Gives output

    You need to check: /templates/webscripts/org/alfresco/slingshot/profile/uploadavatar.post.js
    Implementation in bean:avatarService defined in ../my-alfresco-extensions/wrighting-platform-amp/src/main/resources/alfresco/module/cggh-ldap-platform-amp/context/service-context.xml
    Old file:alfresco/alfresco-open-mirror/5.0.d/repo/root/projects/remote-api/config/alfresco/templates/webscripts/org/alfresco/slingshot/profile/uploadavatar.post.js
    New file:alfresco/alfresco-open-mirror/5.1.g/share/share-services/src/main/resources/alfresco/templates/webscripts/org/alfresco/slingshot/profile/uploadavatar.post.js

    diff output

## Aspects

You can list the classes to which the aspect applies.
```
    "aspects": {
        "BuildPerson.aj": {
            "classes": [
                "org.alfresco.repo.web.scripts.discussion.AbstractDiscussionWebScript"
            ]
        }
    }
```