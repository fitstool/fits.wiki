## Proposal for FITS as a service
There is now a separate project <a href="https://github.com/harvard-lts/FITSservlet">FITSservlet</a> to provide FITS as a service using either Tomcat or JBoss.
<del><h4>Service API</h4>
Pass FITS parameters as file<br>
method: sendFitsExamineResponse()<br>
This method accepts a file's name and path, reads the data file as an inputstream and returns FITS output for client-side examination.
The first tests are using <a href="http://commons.apache.org/dormant/threadpool/" target="_blank">Apache ThreadPool</a>.

<h4>Tomcat deployment architecture</h4>
<br>The Tomcat folder will be added to the base-level folder and include the necessary components (config, build files etc.) to deploy FITS as a service. A new build file will be added (build-fits.xml) to include the extra jars needed in the Tomcat configuration.

Notes:
Clients will still require fits.jar to process the output
</del>