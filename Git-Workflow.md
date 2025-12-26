# Development
1. Create a branch if (and only if) you do not already have one:<br />
`git pull origin main`<br />
`git checkout -b <new-branch-name>`
2. Make your changes, and then, if this is a new branch, add all files:
`git add .`<br />
`git commit -am "... Commit message ..."`<br />
`git push -u origin <new-branch-name>`
3. Continue to develop locally on your branch. Push every time you commit.
4. If anybody else merges into `main` on GitHub, update your copy of `main` and its reflection in your branch, See below for this procedure.
5. When your changes are ready for review, create a new pull request (PR) on GitHub in your branch.
   - Be sure to name your PR appropriately with a short summary description _in the imperative mood_.
   - Make your longer description clear.  Explain the background context if necessary. Outline your plan.
   - At the bottom of the description, write the keyword "Resolves" followed by a space and then the "#" sign and the number of the issue that your changes address.  There should always be an issue for every PR. If your PR addresses more than one issue, use separate `Resolves` statements on separate lines.
   - Choose at least one reviewer.
6. Respond to reviewers' comments explicitly. Let the reviewer mark the comments "resolved" if that is appropriate.
7. When your code is approved, merge it into `main` on GitHub.
8. Be sure to update your local copy of `main` as shown above:<br />
`git switch main`<br />
`git pull`<br />
`git switch <your-branch>`<br />
`git merge main`

# Synchronizing with `main`
Whenever anybody merges code from a pull request into `main`, and before you create a pull request of your own, always update your local copy of `main` and then your branch (which is based on `main`):<br />
`git switch main`<br />
`git pull`<br />
`git switch <your-branch>`<br />
`git merge main`<br />
Resolve any conflicts if necessary. Commit and push. If the contents of `main` embedded within your branch are already the same as the updated `main`, you will not need to commit. If the update is significant, your local Git will probably automatically create a commit and launch your editor (Vi) for any additions to your commit message. Save the message and quit out of Vi (`:wq`), and then enter `git push`.


# Reviews
You must request a review (through a GitHub _pull request_ before your code can become part of the `main` branch of the repository. You must obtain at least one approval from a reviewer before merging.

It is the author of the PR who should merge the PR into `main`. If you approve a PR, please do not merge it; let the author do so. This enables the author to see any last-minute comments and (if necessary) make last-minute changes.

When reviewing, please bear in mind the following:
- The logic must be clear.  Ask questions if it is not.
- Wherever possible, code should _not_ rely on comments for clarity.  Code should be self-explanatory.  We should _avoid comments_ as much as possible.
- Avoid comments! Names should document meanings and purposes and should help make code self-explanatory.
- The logic must be sound.
- We must avoid code duplication.
- Code should be reasonably efficient.
- Code should follow our style guidelines — capitalization, spacing, etc.
- In a class definition, put the public API functions first, starting with the constructors. In the `private` section, put all functions above the data members.
- In implementation files, function implementations should follow the same order as their corresponding declarations in class (`class` or `struct`) definitions.
- The structure of the code base should maintain good _separation of concerns_.
