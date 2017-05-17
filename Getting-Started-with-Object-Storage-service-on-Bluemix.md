The streamsx.objectstorage toolkit supports the following Object Storage services on Bluemix:

[[images/COS.png]]
[[images/Object Storage.png]]

This guide describes the steps for the [Object Storage](https://console.ng.bluemix.net/docs/services/ObjectStorage/os_works_public.html) service.
Select the service, choose "Free" as pricing plan and create it.

When the service is created, you need to create the service credentials.

[[images/Credentials.png]]

The sample application of the toolkit (com.ibm.streamsx.objectstorage.swift.sample) has the following submission time parameters that needs to be set with the credentials marked in red.

* ObjectStorage-ProjectId
* ObjectStorage-UserId
* ObjectStorage-Password

If you have selected London as region, then you need to apply the `ObjectStorage-AccessPoint` parameter with the value `lon.objectstorage.open.softlayer.com`. Dallas is the default region.


In the Streaming Analytics service, click LAUNCH to open the Streams Console, where you can submit and manage your jobs.
Upload the application bundle file `com.ibm.streamsx.objectstorage.swift.sample.Main.sab` from your file system.
Enter the submission parameters `ObjectStorage-ProjectId`, `ObjectStorage-UserId` and `ObjectStorage-Password` with the values from the Service Credentials.

[[images/Submit.png]]