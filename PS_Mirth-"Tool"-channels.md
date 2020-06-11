I wanted to be able to get the db url that is specified in the conf/mirth.properties file, but there seemed to be no API endpoint that provided that information.  With a multiplying population of mirth servers in various testing/staging tiers, ensuring that all are pointing to the correct database has been challenging.

(Heck, it has been challenging even getting them to remember that Mirth always requires a database...)

Not to be daunted by the lack of an API that would do what I wanted, I created "tool" channels.

A "tool" channel is a simple channel that will be placed into the "/tools" subfolder of the PS_Mirth module and will send itself a message containing the desired payload.  In this case, I wanted to get the mirth.properties, so the tool channel is called "Probe_Mirth_Properties.xml".

It is a simple JavaScript Reader channel set to poll once on deployment.  When it polls, the source transformer reads in the conf/mirth.properties file, converts it to XML (using the standard java.util.Properties method for that purpose), and sends that as an XML message.

So, a new PS_Mirth cmdlet was then added, Get-MirthServerProperties which does the following:

* Loads the tool channel in and determines some characteristics about it, the channel id, the source connector type, whether or not it polls on deploy.
* Imports the tool channel into the target server.
* Deploys the tool channel. (Which causes it to poll and send itself a message.)
* Fetch the max msg id in the channel (just in case it's no 1)
* Fetch the message from the channel with the maximum message id.
* Return the contents of the Output destination (datatype XML) as the return from the function.
* Undeploy the tool channel.
* Remove the tool channel.

I then decided this was going to be useful; that now I could deploy a tool channel to get almost anything I wanted from the server, so I split the function out into a more general Invoke-PSMirthTool command which is used by the Get-MirthServerProperties command. 

In testing, the entire process above happens so quickly that I could not get the mirth admin console I was using to catch the probe tool channel in action.  The only evidence was some logging statements I had stuck into the global deploy script as the tool was deployed and removed.