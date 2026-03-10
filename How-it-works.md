This AI reviewer is a GitHub app that listens for the `needs review` label on pull requests in CYF organisation repositories.  
Once a PR is labelled, the app fetches the PR diff and asks the AI via OpenRouter to review it.  
After the review is completed, the GitHub app posts inline feedback on the lines where the comments apply. 

Currently app is using gpt-4.1 as general-purpose option.

If user put 'needs review' label again, ai will re-review the full pr.  