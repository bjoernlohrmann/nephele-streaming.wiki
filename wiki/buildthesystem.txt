====== Build the System ======

===== Get the Source Code =====

The latest source code is available in our Git repository. Unfortunately, our SSL certificate does not have a valid signature chain at the moment. You have to disable GIT's check for that. To check out the code execute: 
<code>
git clone git://github.com/stratosphere-eu/stratosphere.git
</code>


===== Compile the Source Code and Build the System =====

  * Change into the source code root folder:
<code>

cd stratosphere
</code>

  * Compile the code and build the system using [[http://maven.apache.org/download.html|Maven 3]]. The build process will take about 7 minutes. //Unfortunatelly, unit-tests cannot be disabled with ''-DskipTests'' due to a dependency to test code.//
<code>
mvn clean package
</code>

The build resides in 
<code>

./stratosphere-dist/target/stratosphere-dist-0.2-stratosphere-bin/stratosphere-0.2
./stratosphere-dist/target/stratosphere-dist-0.2-stratosphere-bin/stratosphere-0.2.zip
./stratosphere-dist/target/stratosphere-dist-0.2-stratosphere-bin/stratosphere-0.2.tar.gz
</code>