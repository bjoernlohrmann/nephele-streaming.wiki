This is a little overview document for other developers about how the maven deployment to the sonatype snapshot repository works.

In general, deployment with Maven works with the "mvn deploy" command.
Our current setup is automatically deploys using Travis-CI. If the first travis job successfully passes, it starts to deploy.

This is done using the following specification in `.travis.yml`
```yaml
env:
    global: 
        - secure: "XXX"
        - secure: "XXX"
[...]
after_success: 
- "./tools/deploy_to_maven.sh"
```
The file also contains two `secure` statements, which are the encrypted credentials for the deployment to sonatype. There are currently two people at the project that have the credentials to upload to Sonatype: Arvid Heise and Robert Metzger.

Please see the mentioned files and scripts and these issues to fully understand our maven deployment:
 - https://github.com/dimalabs/ozone/issues/125
 - https://github.com/dimalabs/ozone/pull/64
 - https://github.com/dimalabs/ozone/issues/95
 - This commit introduced the deployment: https://github.com/dimalabs/ozone/commit/bbfbc4bac3be5349f6ac8a9e33ee691d85226c91