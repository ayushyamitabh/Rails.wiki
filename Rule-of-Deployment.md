# Keep our master in production
- CI/CD for both firebase function and website is ON. Please only push finished website feature to master branch avoid bug or security issue in our production website.
- Is your responsibility to keep our master branch clean. After you merge your PR into master please make sure the deployment success. With a success build, you should see a green check mark on the right side of your commit, otherwise red cross. You can also click [here](https://travis-ci.com/CSC59939/Rails/builds) to see our travis-ci script.

# Developing feature or patch?
- If you can do it by you own, you can create a branch and work that. Otherwise, I suggest you to create a feature-branch or patch-branch, and create process-branch and work on that. When you finished your work, create new pull request from process-branch to feature-branch. Doing this way your can do code review easier and won't mess up master branch.