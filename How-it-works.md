This AI reviewer is a GitHub app that listens for the `needs review` label on pull requests in CYF organisation repositories.  
Once a PR is labelled, the app fetches the PR diff and asks the AI to review it.  
After the review is completed, the GitHub app posts inline feedback on the lines where the comments apply. 