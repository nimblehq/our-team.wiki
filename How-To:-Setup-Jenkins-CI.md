##Environment:
- Mac OS X (to be able to use XCode, current setup: Mac OS X Yosemite - 10.10.5)
- Java jdk1.8.0_112 (check your own: `$ echo $JAVA_HOME`)
- Try installing the BlueOcean plugins @v1.0.0-b**16** (b17 breaks the system, damn!)
 
##Installations:
- Get the jenkins-v2.x**.pkg** from: https://jenkins.io/
- Go through the installation with default options (install at `/Users/Shared/Jenkins/Home` with address: `localhost:8080`)
- initialAdminPassword: use `$ sudo cat /path/to/secrets/initialAdminPassword` to get it.
- Proceed to install plugins, manually choose these plugins to be installed (or you can proceed to the default setup and install these plugins later in admin panel. Some of these may be redundant but we may sort it out later, currently I'm noting down all the ones that made my setup work):
 - [Active Directory plugin](http://wiki.jenkins-ci.org/display/JENKINS/Active+Directory+Plugin)
 - [Authentication Tokens API Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Authentication+Tokens+API+Plugin)
 - [Blue Ocean beta - All plugins](https://wiki.jenkins-ci.org/display/JENKINS/Blue+Ocean+Plugin)
 - [Branch API Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Branch+API+Plugin)
 - [Conditional BuildStep](https://wiki.jenkins-ci.org/display/JENKINS/Conditional+BuildStep+Plugin)
 - [Config File Provider Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Config+File+Provider+Plugin)
 - [Credentials Binding Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Credentials+Binding+Plugin)
 - [Credentials Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Credentials+Plugin)
 - [Dashboard View](http://wiki.jenkins-ci.org/display/JENKINS/Dashboard+View)
 - [Display URL API](https://wiki.jenkins-ci.org/display/JENKINS/Display+URL+API+Plugin)
 - [Durable Task Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Durable+Task+Plugin)
 - [External Monitor Job Type Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring+external+jobs)
 - [Folder Plugin](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin)
 - [Git plugins](http://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
 - [Git client plugin](http://wiki.jenkins-ci.org/display/JENKINS/Git+Client+Plugin)
 - [GitHub API Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+API+Plugin)
 - [GitHub Auth Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Github+OAuth+Plugin)
 - [GitHub Branch Source Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Branch+Source+Plugin)
 - [GitHub Integration Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Integration+Plugin)
 - [GitHub Organization Folder Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Organization+Folder+Plugin)
 - [GitHub Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Github+Plugin)
 - [Gradle Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Gradle+Plugin)
 - [Pipeline](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Plugin)
 - [Pipeline Graph Analysis Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Graph+Analysis+Plugin)
 - [Pipeline Utility Steps](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Utility+Steps+Plugin)
 - [Pipeline Basic Steps Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Basic+Steps+Plugin)
 - [Pipeline: Build Step](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Build+Step+Plugin)
 - [Pipeline: Job ](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Job+Plugin)
 - [Pipeline: Multibranch ](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Multibranch+Plugin)
 - [Pipeline: SCM Step ](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+SCM+Step+Plugin)
 - [Pipeline: Stage Step](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Stage+Step+Plugin)
 - [Pipeline: Stage View Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Stage+View+Plugin)
 - [Plain Credentials Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Plain+Credentials+Plugin)
 - [Rebuilder](http://wiki.jenkins-ci.org/display/JENKINS/Rebuild+Plugin)
 - [SSH Agent Plugin](http://wiki.jenkins-ci.org/display/JENKINS/SSH+Agent+Plugin)
 - [SSH Credentials Plugin](http://wiki.jenkins-ci.org/display/JENKINS/SSH+Credentials+Plugin)
 - [Workspace Cleanup Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Workspace+Cleanup+Plugin)

###Getting started:
 - Starting the setup you will be ask for credential => create an admin account to access Jenkins.
 - Create a new Item, naming and pick **Multibranch Pipeline** as our desired project type. By using this type we can leverage most of the features from Blue Ocean such as Pull Request watcher, Branch watcher from their new layout, also simplify most of the setup requirements.
 - Configuration for Users of this machine:
   - Go System Preferences -> Users & Group -> add information to the `jenkins` users, set the Password and add it to Administrator group.
   - Login to this `jenkins` user to install: android sdk, android emulator (specific emulator you are aiming to run the test), homebrew, ruby, rvm, npm, appium, rspec (check your own usage on which gems you need). In order to avoid many PATH issues, we should set them up in a separated, fresh environment of jenkins user.
   - Follow [these steps](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) to create and add ssh key to GitHub. **DO NOT MOVE FORWARD IF** you receive failure when running `$ ssh -T git@github.com`.
 - Configuration from the top of jenkins (I'll go from simple to complex):
   - Manage Jenkins -> Global Tool Configuration:
      - Setup your `git` with path to execute here, mine is: `/usr/local/bin/git` . Check yours: `$ which git`
   - Manage Jenkins -> Configure Global Security:
      - Check `Allow anonymous read access`
      - Uncheck `Prevent Cross Site Request Forgery exploits` (//TODO: recheck this, but currently webhook will not be able to reach if we check this)
   - Manage Jenkins -> Configure System:
       - Check on Environment variables and add these Values:
          - ANDROID_HOME: /path/to/your/jenkins/Library/Android/sdk (example: /Users/Shared/Jenkins/Library/Android/sdk)
          - PATH: `/usr/bin:/usr/local/bin:/bin:/usr/sbin:/sbin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools:`
       - Jenkins Location:
          - Jenkins URL: the public url to jenkins, I'm using ngrok now for testing so my link looks like: `https://some_code_in_here.ngrok.io/`
       - GitHub -> Add `Github Server`:
          - API (default): https://api.github.com
          - Tricky part: do this first before you continue: move to `Additional actions` and convert `Login & Password to token` and `From login and password` then `Create token credential`. Refresh the page before you move to the next step.
          - Credential: add valid credential you have created above. Test connection to make sure that the setup is correct.
          - Check on: `Manage hoooks`
          - Override Hook URL: check on `Specify another hook url `. The link for web hook connection should be generated as the format: `http://your_jenkin_public_link/github-webhook/`. Use this to monitor the web hook destination.
       - Git plugin: add the global config username & email.
       - Build GitHub Pull Requests -> Published Jenkins URL: use `http://your_jenkin_public_link/`
       - GitHub Pull Request Builder:
          - Credentials: Use the same credential we created above.
          - Check on: `Auto-manage webhooks`
 - Configuration at Project scope: your_project_folder -> Configure
       - Branch Sources: Add github with these configuration:
          - Owner: the original owner of the repository, in here is `redplanethotels`
          - Scan credentials: import a proper account that can read the proper repository (a page refresh may require so you can proceed on the next step).
          - Repository: choose your desire repository to connect with. (if you see nothing, recheck the credential & config above and fetching again).
          - API Endpoint: GitHub.
          - Choosing which commit to build: check on `Build origin branches` and `Build origin PRs (unmerged head)`

###Next step? 
- Add the `Jenkinsfile` and related bash script files to the branch you want to have jenkins build trigger and push to see the magic happens!
- Some useful tips during usage:
 - To restart jenkins while there no freaking **RESTART** button around the GUI, this tip works:
   - Go to: `http://your_jenkins_url/restart`

###Troubleshoot:
- During the build process, jenkins may not find the proper path to execute (e.g adb: command not found, rspec: command not found). Make sure you add their path to Environment values or sometimes should recheck in your `~/.bash_profile`
- Jenkins is unable to start:
   - Make it always start at booting: `$ sudo defaults write /Library/LaunchDaemons/org.jenkins-ci RunAtLoad -bool YES`
   - or Manually: 
     - sudo chmod +x /Library/LaunchDaemons/org.jenkins-ci.plist
     - sudo chown jenkins /var/log/jenkins
     - launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist
     - launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist
     - launchctl start /Library/LaunchDaemons/org.jenkins-ci.plist
     - sometimes they could be in `/Library/LaunchAgents/org.jenkins.plist`, double check on your setup!
- Credential for github: cannot find or add credential:
    - Try adding from the `Credentials` on the left menu -> select project scope and add credential from username/password.
    - Try adding from Jenkins scope -> `Manage Jenkins` -> `Configure System` -> `Github` -> `Advance` -> `Manage aditional GitHub actions` -> `Convert login and password to token`

- Make sure that you grant chown to usr/local to `jenkins` user: `sudo chown -Rv jenkins /usr/local`
// Leave the trouble here

###Ref:
- https://github.com/jenkinsci/pipeline-plugin/blob/master/TUTORIAL.md
- https://jenkins.io/doc/pipeline/examples/
- https://jenkins.io/doc/pipeline/steps/workflow-basic-steps/
- https://support.cloudbees.com/hc/en-us/articles/224543927-GitHub-webhook-configuration