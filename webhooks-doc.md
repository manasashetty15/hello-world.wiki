# Welcome to the github webhook integration with Jenkins
[Reference url](https://github.com/manasashetty15/hello-world/settings/hooks)
1. First create your repository and decide on which branch you want to be triggered by jenkins for changes done by developers using setting tab in your reposiroty.
2. Change your branch according master/local branch.
3. Create webhook usinf add webhook option in the repository setting.
4. Give payload url as http://jenkins_host_url:8080/github-webhook/.
5. Get your jenkins port exposed localhost:8080 by using ngrok.
6. You will get forwarded url of your jenkins server, copy that and paste in your payload url.
7. Now url looks like forwarded_url/github-webhook/.
8. Select your content type.
9. select type of event which you like to trigger (Eg:push,pull) and then save.
10. Now configure your github in jenkins.
11. Create a job where mention project url, repo url and install github pluggin.
12. Check in github scm build trigger option
13. Save
14. Now verify, when you try to add any file ore delete any file on your mentioned repo branch the jenkins should trigger a build.

