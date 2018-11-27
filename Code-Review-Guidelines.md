# Work assign
Every pull request should correspond to a TODO in GitHub project. If you need to fix bug or make a patch, talk to @ayushyamitabh, he will add a new TODO to project and assign yourself or other to it. `This is import since we need to be clear how PR is assign and created`.

# When posting a code review

## Who to @ in a code review?
I would suggest you always [@hetobias](https://github.com/hetobias) for code review, he is responsible for keeping the documentations up-to-date.
[@khelif96](https://github.com/khelif96) and [@3ayushyamitabh](https://github.com/ayushyamitabh) can help you improve your code quality.
[@LiuYuHao](https://github.com/LiuYuHao) can give you suggestion on performing testing.

# Preparing your code for review

## Make your code easy to review
Code should contain both high-level and in-line comments. High-level comments explain how all the components fit together and how it handles any exceptional cases while in-line comments describe why the code takes its current shape. This will make your code easier to understand for maintainers and reviewers.

If you feel your code review is confusing even after adding documentation, you should specify a starting point for your reviewer and detail which parts of code can be ignored.

In addition, if you make a new API, or a complex function, please include a example of the input and output.

## Read your diff before you send it out for review
Before submitting for review, you should review your own diff for errors. Try to do this through the eyes of someone who has never seen the code before. Look for any decisions that may cause confusion and may need preemptive explanation. If you feel the code is too confusing, you may want to further refine your code before sending it out for review. Catching these issues early will save both you and the reviewers time.

## These things should be included in your PR
- How many hours spent
- What is changed and why
- How this affect existing code
- TODO list (if you have)
- If you see merge conflicts may happen, state it! And post a review/comment to the related pull request.
- __Don't forgot add label to your PR__.

# During a Code Review
## Avoid major changes during code review
If you really need a big change to your code, make a new branch, do your work in the new branch and create a new pull request to the old branch. This will be easier for code review.

For example:
1. Dashboard-branch, need to refactor event card and notification.
2. create new branch called refactor-event-card and refactor-notification. Use `checkout -b new-branch old-branch` to create a new-branch under the old-branch.
3. Create a pull request to old branch.

## Use GitHub code review feature
Use the [Review changes](https://help.github.com/articles/about-pull-request-reviews/) button in the upper-right corner to do code review.