====== Git workflow ======

===== Initial import into an empty repository =====

  * Clone the repository you want to import into your empty repository
<code>
git clone https://<user>@dev.stratosphere.eu/git/<importRep>.git
Cloning into <importRep>...
</code>


  * Change into the repository directory
<code>
cd <importRep>
</code>


  * Push the repository content into the master branch of your empty remote repository
<code>
git push https://<user>@dev.stratosphere.eu/git/<user>.git HEAD:master
Fetching remote heads...
  refs/
  refs/tags/
  refs/heads/
updating 'refs/heads/master' using 'HEAD'
  from 0000000000000000000000000000000000000000
  to   d62951afd832fdee6f47de8cc755ce6aa3391d88
    sending 15699 objects
    done
Updating remote server info
To https://<user>@dev.stratosphere.eu/git/<user>.git
  * [[new|branch]]      HEAD -> master
</code>


  * Clean up and remove the cloned repository
<code>
cd ..

rm -r <importRep>
</code>

  * Continue cloning your repository

===== How to integrate master branch from <other_user> =====

  * Git clone of private repository
<code>
  git clone https://<user>@dev.stratosphere.eu/git/<user>.git
  
  git branch
  ->  * master

  git remote
  -> origin
</code>

  * Add branch from other user
<code>
  git remote add <other_user> https://<user>@dev.stratosphere.eu/git/<other_user>.git
  
  git fetch -v <other_user>
  
  git branch
  -> * master

  git checkout -b <other_user> remotes/<other_user>/master
  
  git branch
  -> * <other_user>
       master
</code>

  * Merge branches
<code>
  git checkout master
  -> Switched to branch 'master'

  git merge <other_user>
  
  git branch
  ->   <other_user>
      * master
</code>

  * Push changes to private directory
<code>
  git push origin master
</code>


===== How to merge own repository with stratosphere master branch =====

<code>
git checkout -b stratosphere remotes/stratosphere/master

git fetch -v stratosphere

git merge master

git push stratosphere master
</code>

