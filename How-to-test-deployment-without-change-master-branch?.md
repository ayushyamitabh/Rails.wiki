* .travis.yml
```
branches:
  only:
  - master
  - /^deploy-.*$/
```

* Deployment happens on master and /^deploy-.*$/. For example, /^(?i:deploy)-.*$/ matches Deploy-2014-06-01 and other branches and tags that start with deploy- in any combination of cases. So make a new branch and call it deploy-*** to test your deployment