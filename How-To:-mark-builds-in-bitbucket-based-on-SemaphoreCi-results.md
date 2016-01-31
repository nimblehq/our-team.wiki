## SemaphoreCI Bitbucket integration
In order to mark pull request build status based on SemaphoreCI results, two scripts are required.

Required ENV (can be set in Environment Variables section:
```
BITBUCKET_CREDENTIALS='bitbucket_user:bitbucket_user_pass' 
BITBUCKET_PROJECT_SLUG='nimbl3/awesome_project'
```

Before (first command in Setup section):

```
curl -u $BITBUCKET_CREDENTIALS -X POST -H "Content-Type: application/json" -d "{\"state\":\"INPROGRESS\",\"key\":\"$SEMAPHORE_BRANCH_ID\",\"url\":\"https://semaphoreci.com\"}" "https://api.bitbucket.org/2.0/repositories/$BITBUCKET_PROJECT_SLUG/commit/$REVISION/statuses/build"
```
(in fact i need to check if Before part is really needed)

After (last command in Post-Thread section):

```
s=$([ "$SEMAPHORE_THREAD_RESULT" == "passed" ] && echo "SUCCESSFUL" || echo "FAILED"); curl -u $BITBUCKET_CREDENTIALS -X PUT -H "Content-Type: application/json" -d "{\"state\":\"$s\",\"url\":\"https://semaphoreci.com\"}" "https://api.bitbucket.org/2.0/repositories/$BITBUCKET_PROJECT_SLUG/commit/$REVISION/statuses/build/$SEMAPHORE_BRANCH_ID"
```